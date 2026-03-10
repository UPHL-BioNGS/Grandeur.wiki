# Quality Assessment subworkflow

The `QUALITY_ASSESSMENT` subworkflow involves processes that run on all input files, regardless of species.

```mermaid
---
Quality Assessment Subworkflow
---
flowchart LR
fastq --> fastqc
fastq --> quast
fasta --> quast
fasta --> MSLT
fasta --> plasmidfinder
fasta --> amrfinderplus
fasta --> checkm2
```

## Relevant params with their default values:

```
# to skip all these processes, set this to true
params.skip_extras = false
# supply a checkm2 database to use checkm2
params.checkm2_db  = null
```

More information about CHECKM2 databases can be found on [another wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/checkm2_database).

## Included processes
- [AMRFINDER](https://github.com/UPHL-BioNGS/Grandeur/wiki/amrfinder)
- [CHECKM2](https://github.com/UPHL-BioNGS/Grandeur/wiki/checkm2)
- [FASTQC](https://github.com/UPHL-BioNGS/Grandeur/wiki/fastqc)
- [MLST](https://github.com/UPHL-BioNGS/Grandeur/wiki/mlst)'
- [PLASMIDFINDER](https://github.com/UPHL-BioNGS/Grandeur/wiki/plasmidfinder)
- [QUAST](https://github.com/UPHL-BioNGS/Grandeur/wiki/quast)