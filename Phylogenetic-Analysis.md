# Phylogenetic Analysis

Grandeur can also compare NGS results from isolates with more information found in the phylogenetic analysis subworkflow [wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis). This feature must be configured by setting 'params.msa = true' by the **End User** on the command line or in a config file, because it does require all of the isolates in the input to be the same species (or similar enough) in order to have a reasonable number of genes in the core genome.

The typical use-case of this sub-workflow is to assist in outbreak investigations. Thus, most of the defaults of Grandeur are assuming that the input files are from potentially closely-related organisms. This means that the organisms should be the same genus and species and are often the same MLST type or other subtype. Other methods for identifying closely-related isolates include sharing the same fastani top hit or have similar mash distance hits. The **End User** can still edit parameters as described in the [wiki page for the phylogenetic_analysis subworkflow](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis).

There are two profiles for multiple sequence analysis (msa) and phylogenetic analysis:
- `msa` : runs input files through the "regular" workflow and will add the genomes with the top fastani scores (can be turned off with `params.fastani_include = false` 
   - params.msa = true
- `just_msa` : only compares input files and will not use any optional processes
  - params.msa = true
  - params.extras = false

For a file structure like the following, all fasta files are in the directory/fastas directory.

```
directory
└── fastas
     └── *fasta
```

Usage:
```bash
# using singularity with params.msa = true
nextflow run UPHL-BioNGS/Grandeur -profile singularity,msa --fastas directory/fastas
```

```bash
# using singularity with params.msa = true and params.extras = false
nextflow run UPHL-BioNGS/Grandeur -profile singularity,just_msa --fastas directory/fastas
```