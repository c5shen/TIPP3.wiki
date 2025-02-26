## Overview
You can create your own reference package with a customized set of genes, their alignments, and their taxonomic trees with maximum-likelihood (ML) branch lengths. See below for an overall structure of files needed to generate a TIPP reference package. See [Notes](#notes-for-requirement) for more information regarding the files needed and how to generate them.

#### **IMPORTANT:** the scripts that are mentioned below can be found under the folder `refpkg_scripts/` on the [GitHub page](https://github.com/c5shen/TIPP3/tree/main/refpkg_scripts).

#### **Folder structure**:
```
[working directory]
|
|--geneA
|  |  est.aln.nuc.fasta          # alignment file
|  |  est.raxml.bestModel        # (for tipp3) RAxML-ng ML tree, model file
|  |  est.raxml.bestTree.rooted  # (for tipp3) RAxML-ng ML tree (rooted)
|  |  est.fasttree.log           # (for tipp3-accurate) FastTree-2 ML log file
|  |  est.fasttree.tre           # (for tipp3-accurate) FastTree-2 ML tree
|  |  species.mapping            # mapping between sequences to taxids in .csv format
|  |  all_taxon.taxonomy         # taxonomy table generated with taxtastic
|  ------------------
|
|--geneB
|  |  est.aln.nuc.fasta
|  |  ...
|
...

```


## Notes for requirement
### 0. Prepare for a local NCBI taxonomy database
You need to create an NCBI taxonomy database using [taxtastic](https://github.com/fhcrc/taxtastic) (v0.10.0+), and you can download the latest NCBI taxdmp file as [taxdmp.zip](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdmp.zip). Without unzipping it, run:
```bash
taxit new_database -z taxdmp.zip
```
This will create a file named `ncbi_taxonomy.db` at the same directory as the taxdmp file. As of Feb 26th, 2025, the `ncbi_taxonomy.db` file created has a size of ~1.1 GB.
> `ncbi_taxonomy.db` is used to extract the corresponding taxonomy tree for each gene.

### 1. Alignment file - `est.aln.nuc.fasta`
This is the alignment file containing all sequences for a gene. In default TIPP3, 38 marker genes in Bacteria/Archaea are used. Given a FASTA file of unaligned sequences of a gene, you can obtain the alignment by running any multiple sequence alignment method such as [MAFFT](https://mafft.cbrc.jp/alignment/software/), [PASTA](https://github.com/smirarab/pasta), [WITCH](https://github.com/c5shen/WITCH), etc.
> `est.aln.nuc.fasta` is used to estimate numeric parameters of the taxonomy tree for each gene.

### 2. (for tipp3) RAxML-ng files - `est.raxml.bestModel`, `est.raxml.bestTree.rooted`
Default TIPP3 uses [BSCAMPP](https://github.com/ewedell/BSCAMPP) to place input reads to marker gene taxonomy trees, which requires maximum likelihood numeric parameters. To estimate the numeric parameters of a marker gene taxonomy tree, you must have the original taxonomy tree (without branch length) on the species in that gene. 

#### (2a) Prepare taxids for sequences as `species.txt`
Assume that your aligned gene sequences look like this (an example using amino acid for demonstration; works the same with nucleotide):
```
>GCF_000010525.1_NC_009937.1_cds_WP_012171330.1_2910
MNVYAIFADHVREAVAALAGELPEAGALDLSRIVVEPPRDAAHGDLATNAAMVLAKDLKMKPRDLAEKIAARLAQVPNVAKVDVAGPGFINLT ...
>GCF_000007365.1_NC_004061.1_cds_WP_011053763.1_240
MNIKYLIKKDIEQALIKINSNYTYEVFIISSKKIELGHYQVDNLMKISSRLKIKPYKLFQKILILIEKKKIYKKIIFSHPGFINIFIKNEWLS ...
>GCF_000007725.1_NC_004545.1_cds_WP_011091356.1_217
...
```
The assumption is that for each sequence, you already have its corresponding taxid/taxonomic name. E.g., Accession number `GCF_000010525.1` corresponds to [A. caulinodans](https://www.ncbi.nlm.nih.gov/datasets/taxonomy/438753) with **taxid 438753**. You can then create a file named `species.txt` that has the same ordering as your alignment file, with `tax_id` as the first row:
```
tax_id
438753
198804
224915
...
```

#### (2b) Prepare mapping between sequences and taxids as `species.mapping`
Once you have both the alignment file and `species.txt` file, you can easily associate each sequence name with their corresponding taxid in the following format, as `species.mapping`:
```
seqname,tax_id
GCF_000010525.1_NC_009937.1_cds_WP_012171330.1_2910,438753
GCF_000007365.1_NC_004061.1_cds_WP_011053763.1_240,198804
GCF_000007725.1_NC_004545.1_cds_WP_011091356.1_217,224915
...
```

#### (2c) Get `taxonomy.table` with taxtastic
```bash
taxit taxtable ncbi_taxonomy.db -i species.txt -o taxonomy.table
```

#### (2d) Get `unrefined.taxonomy` with script `build_taxonomic_tree.py`
```bash
build_taxonomic_tree.py taxonomy.table species.txt unrefined.taxonomy
```

#### (2e) Get `unrefined.taxonomy.renamed` with script `build_unrefined_tree.pl`
```bash
perl build_unrefined_tree.pl species.mapping unrefined.taxonomy unrefined.taxonomy.renamed
```