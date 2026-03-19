GOTREE

About: |
> Gotree handles phylogenetic trees in [Newick](https://en.wikipedia.org/wiki/Newick_format), [Nexus](https://en.wikipedia.org/wiki/Nexus_file), [PhyloXML](http://www.phyloxml.org/) and [Nextstrain/Augur v2](https://docs.nextstrain.org/projects/augur/en/stable/usage/cli/export.html) formats, through several basic commands. Each command may print result (a tree for example) in the standard output, and thus can be piped to the standard input of the next gotree command.

Documentation : https://github.com/evolbioinfo/gotree

Citation : https://pubmed.ncbi.nlm.nih.gov/34396097/

Directory tree:
```
gotree/
├── gotree_iqtree_core_gene_alignment.treefile.png
├── gotree_iqtree_core_gene_alignment.treefile_stats_all.tsv
├── gotree_iqtree_core_gene_alignment.treefile_stats.tsv
├── gotree_iqtree_ska_alignment.treefile.png
├── gotree_iqtree_ska_alignment.treefile_stats_all.tsv
├── gotree_iqtree_ska_alignment.treefile_stats.tsv
├── gotree_mashtree.png
├── gotree_mashtree_stats_all.tsv
├── gotree_mashtree_stats.tsv
└── gotree_summary.tsv

```

Example files:

consesnsus tree `iqtree*.contree`
```
(GCF_000788095.1_ASM78809v1_genomic:0.0226855589,GCF_000758465.1_ASM75846v1_genomic:0.0242346496,(((GCF_000834105.1_ASM83410v1_genomic:0.1216464232,GCF_000972335.1_ASM97233v1_genomic:0.1326421611)100:0.0758826018,GCF_000978875.1_ASM97887v1_genomic:0.0288472196)100:0.0077171799,GCF_000742995.1_ASM74299v1_genomic:0.0272140769)100:0.0095841393);
```

with bootstraps
`iqtree*.treefile`

```
(GCF_000788095.1_ASM78809v1_genomic:0.0226859990,GCF_000758465.1_ASM75846v1_genomic:0.0242347825,(((GCF_000834105.1_ASM83410v1_genomic:0.1216485754,GCF_000972335.1_ASM97233v1_genomic:0.1326448390)100/100:0.0758847478,GCF_000978875.1_ASM97887v1_genomic:0.0288508717)100/100:0.0077156748,GCF_000742995.1_ASM74299v1_genomic:0.0272142934)100/100:0.0095840148);
```

compatible with microcreate (same as `iqtree*.treefile`, but has the `.nwk` at the end)
`iqtree*.treefile.nwk`

```
(GCF_000788095.1_ASM78809v1_genomic:0.0226859990,GCF_000758465.1_ASM75846v1_genomic:0.0242347825,(((GCF_000834105.1_ASM83410v1_genomic:0.1216485754,GCF_000972335.1_ASM97233v1_genomic:0.1326448390)100/100:0.0758847478,GCF_000978875.1_ASM97887v1_genomic:0.0288508717)100/100:0.0077156748,GCF_000742995.1_ASM74299v1_genomic:0.0272142934)100/100:0.0095840148);

```