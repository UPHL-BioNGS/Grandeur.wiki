# Serotyping and other information subworkflow

This subworkflow takes the species information from the [blobtools](https://github.com/UPHL-BioNGS/Grandeur/wiki/blobtools) (optional), [kraken2](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2) (optional), [mash](https://github.com/UPHL-BioNGS/Grandeur/wiki/min_hash_distance), and [fastani](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity) subworkflows to set some flags for downstream species-specific processes as well as relevant processes for all samples.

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
A -- if Klebsiella --> kleborate
A -- if E. coli --> serotypefinder
A -- if E. coli --> shigatyper
A -- if Salmonella --> seqsero2
```

Relevant params with their default values:

```
params.genome_sizes               = workflow.projectDir + "/assets/genome_sizes.json"
params.amrfinderplus_options      = ""
params.bbduk_options              = "k=31 hdist=1"
params.bbmap_options              = ""
params.blast_db_type              = "nt"
params.blastn_options             = "-max_target_seqs 10 -max_hsps 1 -evalue 1e-25"
params.blobtools_create_options   = ""
params.blobtools_view_options     = ""
params.blobtools_plot_options     = "--format png -r species"
params.blobtools_bbmap_options    = ""
params.current_datasets           = true
params.datasets_max_genomes       = 5
params.extras                     = true
params.fastani_include            = true
params.fastani_options            = "--matrix"
params.fasterqdump_options        = ""
params.fastp_options              = "--detect_adapter_for_pe"
params.fastqc_options             = ""
params.fastqscan_options          = ""
params.iqtree2_options            = "-t RANDOM -m GTR+F+I -bb 1000 -alrt 1000"
params.iqtree2_outgroup           = ""
params.kleborate_options          = "-all"
params.kraken2_options            = ""
params.mash_sketch_options        = "-m 2"
params.mash_dist_options          = "-v 0 -d 0.5"
params.mash_max_hits              = 25
params.msa                        = false
params.mlst_options               = ""
params.multiqc_options            = ""
params.plasmidfinder_options      = ""
params.prokka_options             = "--mincontiglen 500 --compliant --locustag locus_tag --centre STAPHB"
params.quast_options              = ""
params.roary_options              = ""
params.roary_min_genes            = 1500
params.seqsero2_options           = "-m a -b mem"
params.serotypefinder_options     = ""
params.shigatyper_options         = ""
params.snp_dists_options          = "-c"
params.spades_options             = "--isolate"