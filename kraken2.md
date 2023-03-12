# Kraken2 subworkflow

[kraken2](https://ccb.jhu.edu/software/kraken2/) is a useful tool for identification of possible inter-species contamination. The kraken2 subworkflow is an optional workflow that requires a kraken2 database. Instructions on how to download a Kraken2 database can be found on a different [wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2_ref).


```mermaid
---
kraken2
---
flowchart LR
fastq --> kraken2
A[fastas or contigs] --> kraken2
database --> kraken2
```

## Relevant params with their default values:
```
params.kraken2_db                 = ""
params.kraken2_options            = ""
```