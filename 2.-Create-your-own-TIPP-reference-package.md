## Overview
You can create your own TIPP reference package with a customized set of genes, their alignments, and their taxonomic trees with maximum-likelihood (ML) branch lengths. For sequences from each gene, you will also need a mapping between each sequence to their NCBI taxid/taxonomic name. For example, `E. coli` will be associated with taxid `562`.

See below for an overall structure of files needed to generate a TIPP reference package. See [Notes](#notes-for-requirement) for more information regarding the files needed and how to generate them.

```
[working directory]
|
|--geneA
|  |  est.aln.nuc.fasta          # alignment file
|  |  est.raxml.bestModel        # (for tipp3) RAxML-ng ML tree, model file
|  |  est.raxml.bestTree.rooted  # (for tipp3) RAxML-ng ML tree (rooted)
|  |  est.fasttree.log           # (for tipp3-accurate) FastTree-2 ML log file
|  |  est.fasttree.tre           # (for tipp3-accurate) FastTree-2 ML tree
|  |  sequences.mapping          # mapping between sequences to taxids in .csv format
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
### 1. Alignment file - `est.aln.nuc.fasta`
TODO