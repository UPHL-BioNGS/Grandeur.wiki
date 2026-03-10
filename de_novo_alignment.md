<!-- https://mermaid.js.org/syntax/flowchart.html -->

# _De novo_ alignment
The 'de_novo_alignment' subworkflow takes reads, filters out low quality reads [fastp](https://github.com/OpenGene/fastp), and then assembles the cleaned reads into contigs via [spades](https://github.com/ablab/spades). In order to prevent errors from failed samples, a filter is put in place to exclude samples that failed sequencing. This threshold can be adjusted with `params.minimum_reads`.


```mermaid
---
de novo alignment
---
flowchart LR
fastq --> fastp
fastp --> spades
fastp --> A[other subworkflows]
spades --> contigs
contigs --> A
```

## Relevant params with their default values:
```
# samples with less than this value will not proceed to assembly
params.minimum_reads  = 10000
```

## Included processes
- [fastp](https://github.com/UPHL-BioNGS/Grandeur/wiki/fastp)
- [spades](https://github.com/UPHL-BioNGS/Grandeur/wiki/spades)