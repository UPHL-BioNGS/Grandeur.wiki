# Serotyping and other information subworkflow

This subworkflow takes the species information from the [blobtools](https://github.com/UPHL-BioNGS/Grandeur/wiki/blobtools) (optional), [kraken2](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2) (optional), [mash](https://github.com/UPHL-BioNGS/Grandeur/wiki/min_hash_distance), and [fastani](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity) subworkflows to set some flags for downstream species-specific processes as well as relevant processes for all samples. 

Coverage is likely the most important output from this subworkflow, and is dependent on the size of the genome in question. There is a json file with the expected sizes of each organism at [Grandeur/assets/genome_sizes.json](), which is determined by the top fastani hit. The end user can supply their own json file with `params.genome_sizes` or [submit an issue](https://github.com/UPHL-BioNGS/Grandeur/issues) if a genome size should be adjusted. 

```mermaid
---
Information Subworkflow
---
flowchart TD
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
A -- if Legionella --> legsta
A -- if Klebsiella --> kleborate
A -- if E. coli --> serotypefinder
A -- if E. coli --> shigatyper
A -- if Salmonella --> seqsero2
```

Please note that shigatyper is likely more useful in distinguishing E. coli from Shigella isolates than tools like mash or fastani.

Relevant params with their default values:

```
params.genome_sizes           = "/path/to/genome_sizes.json"
params.amrfinderplus_options  = ""
params.emmtyper_options       = ""
params.fastqc_options         = ""
params.fastqscan_options      = ""
params.kleborate_options      = "-all"
params.legsta_options         = ""
params.mlst_options           = ""
params.pbptyper_options       = ""
params.plasmidfinder_options  = ""
params.quast_options          = ""
params.seqsero2_options       = "-m a -b mem"
params.serotypefinder_options = ""
params.shigatyper_options     = ""
```