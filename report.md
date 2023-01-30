report

```mermaid
---
de novo alignment
---
flowchart LR
fastq --> bbduk
bbduk --> fastp
fastp --> spades
fastp --> A[other subworkflows]
spades --> contigs
contigs --> A
```

Relevant params with their default values: