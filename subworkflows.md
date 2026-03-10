# Subworkflows

Grandeur is split into several subworkflows. Each subworkflow has its own wiki page.
- [DE_NOVO_ALIGNMENT](https://github.com/UPHL-BioNGS/Grandeur/wiki/de_novo_alignment) (fastq file inputs only)
- [QUALITY_ASSESSMENT](https://github.com/UPHL-BioNGS/Grandeur/wiki/Quality-Assessment)
- [AVERAGE_NUCLEOTIDE_IDENTITY](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity)
- [TAXONOMIC_PROFILING](https://github.com/UPHL-BioNGS/Grandeur/wiki/taxonomic_profiling)
- [SUBTYPING](https://github.com/UPHL-BioNGS/Grandeur/wiki/information)
- [PHYLOGENETIC_ANALYSIS](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis) (skipped by default, set params.msa = true)
- [REPORT](https://github.com/UPHL-BioNGS/Grandeur/wiki/report)
- [TEST](https://github.com/UPHL-BioNGS/Grandeur/wiki/test) (downloads files from ENA and NCBI)




## Relevant params with their default values
```
# when true, will skip QUALITY_ASSESSMENT, AVERAGE_NUCLEOTIDE_IDENTITY, TAXONOMIC_PROFILING, SUBTYPING, and REPORT
params.skip_extras = false
```