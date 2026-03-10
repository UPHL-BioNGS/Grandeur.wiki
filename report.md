# Summary or Final Report

It is helpful to have a small simple file with a summary of information. This file is even better with charts and graphs. As such, three files are generated at the end of the workflow.
1. grandeur_summary.tsv and grandeur_summary.txt
2. grandeur_extended_summary.tsv and grandeur_extended_summary.txt
3. multiqc.html

If you are using nextflow tower to run this workflow (not using -with-tower on the command line), these files _should_ appear in the reports section.


```
grandeur_summary.tsv
grandeur_summary.txt
summary/
├── grandeur_extended_summary.tsv
├── grandeur_extended_summary.txt
├── software_versions_mqc.yml
└── software_versions.yml
```

## Coverage estimates

Coverage is likely the most important output from this subworkflow, and is dependent on the number of reads, the length of the reads, and the size of the genome in question. There is a json file with the expected sizes of each organism at [Grandeur/assets/genome_sizes.json](https://github.com/UPHL-BioNGS/Grandeur/blob/main/assets/genome_sizes.json), which is determined by the predicted organism. The end user can supply their own json file with `params.genome_sizes`. Please [submit an issue](https://github.com/UPHL-BioNGS/Grandeur/issues) if a genome size should be adjusted. 

## Summary
Each process is designed to give some sort of output. These output files are collected and merged into the 'grandeur_extended_summary.tsv' (tab delimited) and 'grandeur_extended_summary.txt' (semi-colon delimited) files in the Grandeur/summary directory. These two files have a lot of columns, so a subset of these columns were chose for '{params.outdir}/grandeur_summary.tsv' (tab delimited) and '{params.outdir}/grandeur_summary.txt' (semi-colon delimited) in the main output directory. 

```mermaid
---
Summary
---
flowchart LR
subworkflows --> extended_summary --> final_summary
```

## MultiQC

MultiQC is a terrific tool that creates graphs from commonly used tools. 

The goal has been to add each analysis to MultiQC is some way - of which some look worse than others.

The MultiQC_report.html file is located in '{params.outdir}/multiqc'.


## Relevant params with their default values:
```
# used to designate some default values for genomes sizes
# mostly for dev testing
params.genome_sizes = "/path/to/genome_sizes.json"
```

## Included processes
- MQC_PREP is a custom process that takes the versions.yml files and other input and formats them for MULTIQC.
- SUMMARY is a custom process that takes the results from ALL processes and creates summary files.
- VERSIONS is a custom process that takes all the versions.yml files and parses them into one final file for MULTIQC.
- [MULTIQC](https://github.com/UPHL-BioNGS/Grandeur/wiki/multiqc) puts everything together in a wonderful html document.