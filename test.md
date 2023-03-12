# Test subworkflow

There are tests available for Grandeur using the 'test' profile.

```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity,test
```

There is a caveat that this test subworkflow will not work for all users and systems because we decided to be fancy and use fasterq-dump in `quay.io/biocontainers/sra-tools:2.11.0--pl5321ha49a11a_3` [container](https://quay.io/repository/biocontainers/sra-tools) instead of just using `wget` from the [ENA](https://www.ebi.ac.uk/ena/browser/). All this subworkflow does is download samples from the SRA using fasterq-dump, so if fasterq-dump fails due to authentication issues, the entire subworkflow and workflow fails. We are hoping to change this in the next release.

```mermaid
---
test subworkflow
---
flowchart LR
fasterq-dump --> fastqs
fastqs --> A["other subworkflows"]
```

If the test profiles do not work, the SRA accession can be downloaded from the SRA/ENA, compressed, and then used as normal files. The SRA accessions used in testing are below.

Relevant params with their default values:
```
params.sra_accessions      = []
params.fasterqdump_options = ""

# test0 and test1
params.sra_accessions      = ["SRR11725329", "SRR13643280", "SRR14436834", "SRR14634837", "SRR7738178", "SRR7889058"]
# test2-5
params.sra_accessions      = ["SRR22314961", "SRR22314960", "SRR22314959", "SRR22314958" ]
```