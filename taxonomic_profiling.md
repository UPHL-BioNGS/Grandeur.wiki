# TAXONOMIC PROFILING

The `TAXONOMIC_PROFILING` subworkflow takes raw reads and/or assembled contigs (FASTAs) and rapidly identifies the taxonomic composition of the samples. Instead of computationally heavy alignments, it relies on fast, robust k-mer and MinHash sketching techniques. 

It utilizes [Kraken2](https://github.com/DerrickWood/kraken2) for exact-match k-mer classification, [Mash](https://github.com/marbl/Mash) (`mash dist` and `mash screen`) for distance estimation and genome containment, and [Sylph](https://github.com/bluenote-1577/sylph) for statistical profiling. Outputs are aggregated into summary tables and a unified species list that can be used downstream to automatically download reference genomes.

```mermaid
---
taxonomic profiling
---
flowchart LR
    fastq --> kraken2
    fastq --> mash_dist
    fastq --> mash_screen
    fastq --> sylph
    
    fasta --> mash_dist
    fasta --> mash_screen
    fasta --> sylph

    kraken2 --> summaries[summary reports]
    mash_dist --> summaries
    mash_screen --> summaries
    sylph --> summaries
    

```

## Relevant params with their default values:
```
params.kraken2_db  = null
params.mash_db     = null
params.sylph_db    = null
# set to true to skip this workflow
params.skip_extras = false
```

More documentation about adding custom references can be found on a separate [wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/User-supplied-reference-files-and-databases).
- [mash_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/mash)
- [sylph_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/sylph_db)
- [kraken2_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2_ref)

## Included processes
- [KRAKEN2](https://github.com/UPHL-BioNGS/Grandeur/wiki/datasets)
- [MASH_DIST](https://github.com/UPHL-BioNGS/Grandeur/wiki/datasets)
- [MASH_SCREEN](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity#custom-reference-process)
- [SYLPH](https://github.com/UPHL-BioNGS/Grandeur/wiki/spestimator)