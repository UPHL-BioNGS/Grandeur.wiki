# mash subworkflow

[Mash dist](https://github.com/marbl/Mash) isn't really built to identify contamination (which is why there are optional [Kraken2](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2) and [Blobtools](https://github.com/UPHL-BioNGS/Grandeur/wiki/blobtools) subworkflows), but it can quickly look through a large number of references for similar hits. As such, [mash dist](https://mash.readthedocs.io/en/latest/tutorials.html) is being used here to identity possible sequences rather than attempting to characterize the reads. There is a plan to use [mash screen](https://mash.readthedocs.io/en/latest/tutorials.html#screening-a-read-set-for-containment-of-refseq-genomes) instead of mash dist in the future, but the estimated date of completion for that is still very loose. 

```mermaid
---
min hash distance
---
flowchart LR
fastq --> mash
contigs --> mash
mash --> A[other subworkflows]
```

There is a way to supply a custom mash reference file. Instructions are found on a different page in [this wiki](https://github.com/UPHL-BioNGS/Grandeur/wiki/mash).

## Relevant params with their default values:
```
# number of mash dist hits to save
params.mash_max_hits = 25
# specifying a different mash reference file
params.mash_db       = ""
```