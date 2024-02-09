# Serotyping and other information subworkflow

This subworkflow takes the species information from the [blobtools](https://github.com/UPHL-BioNGS/Grandeur/wiki/blobtools) (optional), [kraken2](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2) (optional), [mash](https://github.com/UPHL-BioNGS/Grandeur/wiki/min_hash_distance), and [fastani](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity) subworkflows to set some flags for downstream species-specific processes as well as relevant processes for all samples. 

```mermaid
---
Information Subworkflow
---
flowchart LR
Q --> fastqc
Q["fastq"] --> A
F["fasta"] --> A
blobtools .-> A["determine species"]
kraken2 .-> A
mash --> A
fastani --> A
A -- get size --> fastqscan
A -- for plus --> AMRfinderPlus
F --> quast
F --> MSLT
F --> plasmidfinder
A -- if S. pyogenes --> emmtyper
A -- if S. pneumoniae --> pbptyper
A -- if Legionella --> elgato
A -- if Klebsiella --> kleborate
A -- if E. coli --> serotypefinder
A -- if E. coli --> shigatyper
A -- if Salmonella --> seqsero2
A -- if Mycobacterium --> drprg
A -- if Mycobacterium --> mykrobe
```

Please note that shigatyper is likely more useful in distinguishing E. coli from Shigella isolates than tools like mash or fastani.

## Relevant params with their default values:

```
# to skip all these processes, set this to true
params.skip_extras   = false
# number of mash dist hits to use for speciation estimates
params.mash_max_hits = 25
```