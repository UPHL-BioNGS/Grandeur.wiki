# mash subworkflow

Mash isn't really built to identify contamination (which is why there are optional Kraken2 and Blobtools subworkflows), but it can quickly look through a reference for large number of similar hits. As such, mash dist is being used here to identity possible sequences rather than attempting to characterize the reads. There is a plan to use mash screen instead of mash dist in the future, but the estimated date of completion for that is still very loose. 

```mermaid
---
min hash distance
---
flowchart LR
fastq --> mash
contigs --> mash
mash --> A[other subworkflows]
```

Relevant params with their default values:
```
params.mash_sketch_options = "-m 2"
params.mash_dist_options   = "-v 0 -d 0.5"
params.mash_max_hits       = 25
```