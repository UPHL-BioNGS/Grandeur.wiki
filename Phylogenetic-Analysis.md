# Phylogenetic Analysis

Grandeur can preform a core genome phylogenetic analysis, but this is not the default setting. More information found in the phylogenetic analysis subworkflow [wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis), but this can get you started.

On the command line, the msa flag can be used by
```
nextflow run UPHL-BioNGS/Granduer <insert other options> --msa
```

The `params.msa` parameter can be set to `true` in a config file by including a line like the following:
```
params.msa = true
```

This triggers a subworkflow that annotates each fasta file (either read as input or created by the [_de novo_ assembly subworkflow](https://github.com/UPHL-BioNGS/Grandeur/wiki/de_novo_alignment)) with [prokka](https://github.com/tseemann/prokka). Genes that are shared by 99% of the input samples become the core genome. The core genome is then aligned by [panaroo](https://github.com/gtonkinhill/panaroo) and furthered analyzed by downstream processes. 

The intention of this sub-workflow is to assist in outbreak investigations. Thus, most of the defaults of Grandeur are assuming that the input files are from potentially closely-related organisms. This means that the organisms should be the same _genus_ and _species_ and are often the same MLST type or other subtype. Other methods for identifying closely-related isolates include sharing the same fastani top hit or have similar mash distance hits. The **End User** can still edit parameters as described in the [wiki page for the phylogenetic_analysis subworkflow](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis).

To be clear, reads are not mapped to any sort of reference in this workflow, nor is there a standard set of genes that is being adhered to. This means one sample that is not like the others can cause errors. This also means that the addition or subtraction of samples used as input can change the downstream results. On the plus side, this also means that this method can be used for isolates of rare species and rare mlst types without extra effort.

There are two profiles for multiple sequence analysis (msa) and phylogenetic analysis:
- `msa` : runs input files through the "regular" workflow and will add the genomes with the top fastani scores (can be turned off with `params.fastani_include = false` 
   - params.msa = true
- `just_msa` : only compares input files and will not use any optional processes
  - params.msa = true
  - params.skip_extras = true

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