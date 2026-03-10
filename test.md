# Test subworkflow

There are tests available for Grandeur using the 'test' profile.

```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity,test
```

There is a caveat that this test subworkflow will not work for all users and systems because reads are downloaded the [ENA](https://www.ebi.ac.uk/ena/browser/) and genomes are download from [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/) and require a reliable internet connection. All this subworkflow does is download fastq files, so if that fails the entire subworkflow and workflow fails.

```mermaid
---
test subworkflow
---
flowchart LR
B["SRA Accessions"] --> fastqs
fastqs --> A["other subworkflows"]
C["Genomes Accessions"] --> fastas
fastas --> A["other subworkflows"]
```

If the test profiles do not work, the SRA accession can be downloaded from the SRA/ENA, compressed, and then used as normal files. The SRA accessions used in testing are below.

## Relevant params with their default values:
```
params.sra_accessions    = []
params.genome_accessions = []
```

These values are provided as a list, and can be specified easiest in a config file. These are some values used for testing
```
# test0 and test1
params.sra_accessions    = ["SRR11725329", "SRR13643280", "SRR14436834", "SRR14634837", "SRR7738178", "SRR7889058"]
# test2-5
params.sra_accessions    = ["SRR22314961", "SRR22314960", "SRR22314959", "SRR22314958" ]
# test 8
params.genome_accessions = ["GCF_900475035.1", "GCF_022869605.1", "GCF_002055535.1", "GCF_004028355.1" ]
```

## Included processes

- DOWNLOAD_FASTQ: Uses [enaDataGet](https://github.com/enasequence/enaBrowserTools) to download FASTQ files from the ENA
- DOWNLOAD_GENOME: Used [Datasets](https://www.ncbi.nlm.nih.gov/datasets/) to download FASTA files from NCBI