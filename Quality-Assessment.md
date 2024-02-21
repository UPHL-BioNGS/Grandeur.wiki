# Quality Assessment subworkflow

This subworkflow does not use species information, but contains useful tools to evaluate the quality of the input files.

```mermaid
---
Quality Assessment Subworkflow
---
flowchart LR
fastq --> fastqc
fastq --> circulocov
fasta --> circulocov
fasta --> quast
fasta --> MSLT
fasta --> plasmidfinder
```

## Relevant params with their default values:

```
# to skip all these processes, set this to true
params.skip_extras   = false
```