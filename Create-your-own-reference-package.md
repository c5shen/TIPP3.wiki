# Overview
You can create your own reference package with a customized set of genes, their alignments, and their taxonomic trees with maximum likelihood (ML) branch lengths.

* See [Needed Files](#needed-files) for the initially needed files and how to obtain them.
* See [Detailed Steps](#detailed-steps) for the following steps to generate all files required for the TIPP reference package.
* See [Final Step](#finally-create-the-reference-package) to create the reference package from all the generated files.

> **Important:** All scripts mentioned below can be found in the folder `refpkg_scripts/` on the [GitHub page](https://github.com/c5shen/TIPP3/tree/main/refpkg_scripts).

> **Recommendation:** If you are in an HPC environment (e.g., Slurm), it is recommended to submit jobs in parallel for each gene to speed up the process. After the files of all genes are prepared properly, you can run the final script to create the reference package.

# Example Workflow
#### Jupyter notebook with an example
See [this Jupyter Notebook](https://github.com/c5shen/TIPP3/tree/main/refpkg_scripts/example_workflow) for an example workflow to create a TIPP reference package with one example gene and its sequences, using only the needed files. The notebook also contains a detailed walkthrough of the steps described in [Detailed Steps](#detailed-steps). Finally, the notebook will also create the final reference package that can be used with the TIPP3 software.

#### Python script for one gene
For a workflow to generate files for just one gene (i.e., so that you can submit jobs in an HPC environment for all genes), please run the following script, where `[gene folder]` is named after the gene and contains all needed files for that gene, and `[path to ncbi_taxonomy.db]` is the path to the NCBI taxonomy database file (see below on how to generate it).
> Note: running for one gene will only generate all files for that gene. To create the final reference package, please run the script shown in [Final Step](#finally-create-the-reference-package).
```
python workflow_one_gene.py [gene folder] [path to ncbi_taxonomy.db]
```

# **Needed Files**
You need the following files to start the process:
```
[working directory]
|  ncbi_taxonomy.db              # NCBI taxonomy database
|
|--geneA
|  |  est.aln.nuc.fasta          # alignment file with gene sequences
|  |  species.txt                # taxids of gene sequences (same order)
|  |  species.mapping            # mapping between sequences to taxids in .csv format
|  ------------------
|
|--geneB
|  |  est.aln.nuc.fasta
|  |  ...
|
...
```

### 1. NCBI taxonomy database - `ncbi_taxonomy.db`
You need to create an NCBI taxonomy database using [taxtastic](https://github.com/fhcrc/taxtastic) (v0.10.0+). You can download the latest NCBI `taxdmp` file [taxdmp.zip](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip). Without unzipping it, run:
```
taxit new_database -z taxdmp.zip
```
This will create a file named `ncbi_taxonomy.db` in the current directory. As of Feb 26th, 2025, the `ncbi_taxonomy.db` file created has a size of ~1.1 GB.
> `ncbi_taxonomy.db` is used to extract the corresponding taxonomy tree for each gene.

### 2. Alignment file - `est.aln.nuc.fasta`
This is the alignment file containing all sequences for a gene (e.g., TIPP3 uses 38 marker genes from Bacteria/Archaea). Given a FASTA file of unaligned sequences of a gene, you can obtain the alignment by running any multiple sequence alignment method such as [MAGUS](https://github.com/vlasmirnov/MAGUS) (**recommended**), [MAFFT](https://mafft.cbrc.jp/alignment/software/), etc.
Your alignment file could look like this:
```
>GCF_000010525.1_NC_009937.1_cds_WP_012171330.1_2910
ATGAAC---GTCTACGCGATCTTCGCCGATCACGTGAGAGAAGCCGTCGCCGCTCTTGCC ...
>GCF_000007365.1_NC_004061.1_cds_WP_011053763.1_240
---------------ATGAATATAAAATATCTAATAAAAAAAGATATTGAACAAGCTTTA ...
>GCF_000007725.1_NC_004545.1_cds_WP_011091356.1_217
---------------ATGACTATTAAATCTATAATATCAAAACACATTAAAAAAGTATTA ...
...
```

> `est.aln.nuc.fasta` is used to estimate numeric parameters of the taxonomy tree for each gene.

### 3. Taxids - `species.txt` and `species.mapping`
For each sequence in your alignment, the assumption is that you have the corresponding taxid/taxonomic name. E.g., Accession number `GCF_000010525.1` corresponds to [A. caulinodans](https://www.ncbi.nlm.nih.gov/datasets/taxonomy/438753) with **taxid 438753**. You can then create a file named `species.txt` that has the same ordering as your alignment file, with `tax_id` as the first row:
```
tax_id
438753
198804
224915
...
```

Once you have both the alignment file and `species.txt` file, you can easily associate each sequence name with their corresponding taxid in the following format, as `species.mapping`:
```
seqname,tax_id
GCF_000010525.1_NC_009937.1_cds_WP_012171330.1_2910,438753
GCF_000007365.1_NC_004061.1_cds_WP_011053763.1_240,198804
GCF_000007725.1_NC_004545.1_cds_WP_011091356.1_217,224915
...
```
> `species.txt` and `species.mapping` are used to extract the taxonomy tree with the corresponding taxids for each gene.

# Detailed Steps
The following steps will use the files above to create the additional files for the customized TIPP reference package. The additional files have the following structure:
```
[working directory]
|
|--geneA
|  |  (est.aln.nuc.fasta, ...)
|  |  species.updated.txt        # updated species taxids based on the latest NCBI taxonomy
|  |  species.updated.mapping    # updated species taxid mapping
|  |  all_taxon.taxonomy         # cleaned taxonomy table of included species
|  |  unrefined.taxonomy.renamed # initial taxonomy tree, input to RAxML-ng
|  |  est.raxml.bestModel        # (for tipp3) RAxML-ng ML tree estimation, model file
|  |  est.raxml.bestTree.rooted  # (for tipp3) RAxML-ng ML tree estimation, rooted taxonomy tree
|  |  est.fasttree.log           # (for tipp3-accurate) FastTree-2 ML tree estimation, log file
|  |  est.fasttree.tre           # (for tipp3-accurate) FastTree-2 ML tree estimation, rooted taxonomy tree
|  ------------------
|
|--geneB
|  |  (est.aln.nuc.fasta, ...)
|  |  ...
|
...
```

### 1. Updated species taxids - `species.updated.txt` and `species.updated.mapping`
```
taxit update_taxids species.txt ncbi_taxonomy.db -o species.updated.txt
```
```
taxit update_taxids species.mapping ncbi_taxonomy.db -o species.updated.mapping
```

### 2. Taxonomy table - `all_taxon.taxonomy`
#### (2a) Get `taxonomy.table` with taxtastic
```
taxit taxtable ncbi_taxonomy.db -i species.updated.txt -o taxonomy.table
```

#### (2b) Get `all_taxon.taxonomy` with script `clean_taxonomy_table.py`
```
python clean_taxonomy_table.py taxonomy.table all_taxon.taxonomy
```

### 3. Initial taxonomy tree - `unrefined.taxonomy.renamed`
#### (3a) Get `unrefined.taxonomy` with script `build_taxonomic_tree.py`.
> **Note:** Both species.updated.txt and species.updated.mapping may be updated if unifurication is detected in the taxonomy tree.
          E.g., if we have the following taxids: 57493 --> 1275 --> 136273. Then, both nodes 1275 and 136273 have sequences
          assigned to them. However, since node 1275 only has one child, it will be "contracted" when eliminating unifurication.
          Thus, sequences assigned to it may not appear in the `unrefined.taxonomy.renamed` file, and alignments need be adjusted
          remove these "missing" sequences. Otherwise, running RAxML-ng will have errors with missing leaves.
          
> This is a rare event, and the current solution is to modify nodes so that if we find a unifuricating node with taxid
          and sequences are assigned to it, we will contract all branches below this node and re-assign the sequences belonging
          to leaves of this subtree (rooted at the unifuricating node) to this node. Then, both `species.updated.txt` and
          `species.updated.mapping` would be updated to reflect the reassignment of taxids (to the affected sequences).
```
python build_taxonomic_tree.py taxonomy.table species.updated.txt species.updated.mapping unrefined.taxonomy
```

#### (3b) Get `unrefined.taxonomy.renamed` with script `build_unrefined_tree.pl`
```
perl build_unrefined_tree.pl species.updated.mapping unrefined.taxonomy unrefined.taxonomy.renamed
```

### 4. (for tipp3) RAxML-ng files - `est.raxml.bestModel` and `est.raxml.bestTree.rooted`
`tipp3` (TIPP3-fast in the paper) uses [BSCAMPP](https://github.com/ewedell/BSCAMPP) to place input reads to marker gene taxonomy trees, which requires maximum likelihood numeric parameters. To estimate the numeric parameters of a marker gene taxonomy tree, you must have the original taxonomy tree (without branch length) on the species in that gene.

#### (4a) Get `est.aln.nuc.masked95.fasta` by masking sites with $\geq 95$% gaps in the alignment, with script `mask_alignment.py`
```
python mask_alignment.py est.aln.nuc.fasta est.aln.nuc.masked95.fasta 0.95
```

#### (4b) Randomly resolve polytomies and remove internal node labels in the taxonomy tree as the starting tree for RAxML-ng, with script `resolve_polytomies.py`
```
python resolve_polytomies.py unrefined.taxonomy.renamed raxml.starting.tre
```

#### (4c) Run RAxML-ng with the taxonomy tree as the constraint, with the masked alignment and starting tree (e.g., 16 threads)
```
raxml-ng --msa est.aln.nuc.masked95.fasta --model GTR+G --tree raxml.starting.tre --tree-constraint unrefined.taxonomy.renamed --brlen scaled --force perf_threads --prefix est --threads 16
```

#### (4d) Add back the taxonomy information to the RAxML-ng ML tree, and reroot at taxid `131567` with `relabel_tree.py`
```
python relabel_tree.py unrefined.taxonomy.renamed est.raxml.bestTree est.raxml.bestTree.rooted 131567
```

### 5. (for tipp3-accurate) FastTree-2 files - `est.fasttree.log` and `est.fasttree.tre`
`tipp3-accurate` (TIPP3 in the paper) uses [pplacer](https://github.com/matsen/pplacer) to place input reads to marker gene taxonomy trees, which is recommended to use with taxtastic reference packages. To create a taxtastic reference package, we re-estimate the branch lengths of the RAxML-ng tree with FastTree-2.

We use the multi-threaded version of FastTree-2. The source code for FastTree-2 can be downloaded from [FastTree.c](https://morgannprice.github.io/fasttree/FastTree.c). To compile multi-threaded "FastTreeMP" with OpenMP, run
```
gcc -DOPENMP -fopenmp -O3 -finline-functions -funroll-loops -Wall -o FastTreeMP FastTree.c -lm
```

#### (5a) Enable multi-threading with `FastTreeMP` (e.g., 16 threads)
```
export OMP_NUM_THREADS=16
```

#### (5b) Run FastTreeMP with the rooted RAxML-ng output tree as the starting tree.
> Note: Add `-nt` to run FastTree-2 with nucleotide sequences.
```
FastTreeMP -nosupport -gtr -gamma [-nt] -mllen -nome -log est.fasttree.log -intree est.raxml.bestTree.rooted < est.aln.nuc.fasta > est.fasttree.tre
```

# Finally, create the reference package
Now that all files are generated accordingly for each gene, you can do the final step to create the TIPP reference package. Run the following script to create the reference package at a new directory named `custom_tipp_refpkg/`. The script requires you to have `makeblastdb` installed. The latest BLAST+ software is available at [the BLAST+ website](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/).

Additionally, the script uses multiprocessing to speed up the process (e.g., 16 threads).

> Note: By default, we use a "version tag" `markers-v4` to track the refpkg versioning. All files will be under the `custom_tipp_refpkg/markers-v4/` directory. `[workdir]` points to the directory of all genes and their files you generated so far. Each gene should have its own folder.
```
create_tipp_refpkg.py [workdir] ncbi_taxonomy.db custom_tipp_refpkg 16
```
