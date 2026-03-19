# Phylogenetic analysis

This workflow is mainly intended to be a reproducible workflow to help epidemiologists with their outbreak investigations in a research setting. This subworkflow is skipped by default because it does not skip or sort samples. Thus, all samples put into the workflow must be "similar enough" for downstream analysis. The default for "similar enough" is that each sample shares at least 1,500 genes across all input samples for their collective core genome. This threshold can be adjusted with `params.min_core_genes`. Additionally, this workflow will not continue unless there are at least four genomes to compare. This is a requirement by IQTree and cannot be adjusted.

[Mashtree](https://github.com/lskatz/mashtree) and [core genome evaluation](https://github.com/UPHL-BioNGS/Grandeur/wiki/core-genome-evaluation) (custom script) may be useful in understanding sample outliers that may need to be removed from the analysis.

To allow this subworkflow to run, set `params.msa = true`.

```mermaid
---
title: Phylogenetic Analysis Subworkflow
---
flowchart LR
    A["Contigs"] --> prokka
    A --> ska2
    A --> mashtree
    
    C["ANI Top hits (Optional)"] -.-> A
    D["Input files"] --> A
    
    prokka --> panaroo
    panaroo --> B["snp-dists"]
    ska2 --> B
    
    panaroo --> iqtree
    ska2 --> iqtree
    
    B --> heatcluster
    iqtree --> gotree
    mashtree --> gotree
```


## Relevant params 
- 'params.annotator' 
    - Specifies what is used to annotate assemblies (impacts what genes are predicted)
    - Options are 'prokka', 'bakta', or 'none'
- 'params.aligner'
    - Specifies what is used to align core genome (the genes that organisms all share)
    - Options are 'panaroo', 'roary', or 'none'
- 'params.min_core_genes'
    - Specifies the minimum number of genes that must be shared.
    - The number of genes that are shared will differ based on the organism and purpose 
      of the analysis
- 'params.min_core_per'
    - Specifies the minimum percentage of genes identified that are shared by the other
      input files. If the number of core genes is very low, it may be worth 
      investigating the samples with low shared gene content and considering removing 
      them from the analysis if they are outliers or of poor quality.
    - A general rule of thumb is that at least 70% of the genes should be shared to have 
      a robust core genome when evaluating outbreaks. 
- 'params.exclude_top_hit'
    - When 'true', subworkflow does not add the top hits identified in SKANI_DIST.
    - When 'false', subworkflow will not add SKANI_DIST results.
- 'params.skip_extras'
    - When 'true', subworkflow does not run skani and cannot use the skani top hit in 
      analysis.

## Included processes
- [GOTREE](https://github.com/UPHL-BioNGS/Grandeur/wiki/gotree)
- [BAKTA](https://github.com/UPHL-BioNGS/Grandeur/wiki/bakta)
- [CORE_GENOME_EVALUATION](https://github.com/UPHL-BioNGS/Grandeur/wiki/core-genome-evaluation)
- [IQTREE](https://github.com/UPHL-BioNGS/Grandeur/wiki/iqtree2)
- [HEATCLUSTER](https://github.com/UPHL-BioNGS/Grandeur/wiki/heatcluster)
- [MASHTREE](https://github.com/UPHL-BioNGS/Grandeur/wiki/mashtree)
- [PANAROO](https://github.com/UPHL-BioNGS/Grandeur/wiki/panaroo)
- [PROKKA](https://github.com/UPHL-BioNGS/Grandeur/wiki/prokka)
- [ROARY](https://github.com/UPHL-BioNGS/Grandeur/wiki/roary)
- [SKA](https://github.com/UPHL-BioNGS/Grandeur/wiki/ska)
- [SNP-DISTS](https://github.com/UPHL-BioNGS/Grandeur/wiki/snp-dists)

## Visualizing the tree
It has historically been difficult to find a tool that creates a high-quality tree in a command-line interface that automatically resizes text and nodes appropriately. Grandeur utilizes **Gotree** to generate a rough initial look at what the phylogenetic tree looks like (saved in the `gotree` output directory as a `.png`). 

For advanced visualization, the raw `.nwk` files (such as `iqtree_core_gene_alignment.treefile.nwk` or `iqtree_ska_alignment.treefile.nwk` found in the `iqtree` output folder) can be exported and visualized through multiple external tools, such as:
* [ggtree](https://yulab-smu.top/treedata-book/)
* [Microreact](https://microreact.org/)
* [iTOL](https://itol.embl.de/)

