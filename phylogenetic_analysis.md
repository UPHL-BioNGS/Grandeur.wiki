# Phylogenetic analysis

This workflow is mainly intended to be a reproducible workflow to help epidemiologists with their outbreak investigations in a research setting. This subworkflow is skipped by default because it does not skip or sort samples. Thus, all samples put into the workflow much be "similar enough" for downstream analysis. The default for "similar enough" is that each sample shares at least 1,500 genes in their core genome. This threshold can be adjusted with `params.roary_min_genes`. Additionally, this workflow will not continue unless there are at least four genomes to compare. This is a requirement by IQTree2 and cannot be adjusted.

To allow this subworkflow to run, set `params.msa = true`.

## Adding in top hits from FastANI

The default method is to include the top FastANI hit for each sample in the comparison of isolates. 

```mermaid
---
Phylogenetic analysis with FastANI (default)
---
flowchart LR
A["contigs"] --> prokka
C["FastANI top hits"] --> prokka
prokka --> roary
roary --> iqtree2
roary --> B["snp-dists"]
```
Relevant params ('params.msa' has be set to 'true'):
```
params.extras                     = true
params.fastani_include            = true
params.iqtree2_options            = "-t RANDOM -m GTR+F+I -bb 1000 -alrt 1000"
params.iqtree2_outgroup           = ""
params.msa                        = true
params.prokka_options             = "--mincontiglen 500 --compliant --locustag locus_tag --centre STAPHB"
params.roary_options              = ""
params.roary_min_genes            = 1500
params.snp_dists_options          = "-c"
```

## Not adding in the top hits from FastANI

Adding in the top hit from FastANI may introduce genomes into the analysis that inhibit the workflow from moving forward. This behavior can be disabled by setting `params.fastani_include` to `false`. This is also the preferred option for when there's a desired outgroup.

```mermaid
---
Phylogenetic analysis without FastANI
---
flowchart LR
A["contigs"] --> prokka
prokka --> roary
roary --> iqtree2
roary --> B["snp-dists"]
```

Relevant params ('params.msa' and 'params.fastani_include' are changed from their default value):
```
params.extras                     = true
params.fastani_include            = false
params.iqtree2_options            = "-t RANDOM -m GTR+F+I -bb 1000 -alrt 1000"
params.iqtree2_outgroup           = ""
params.msa                        = true
params.prokka_options             = "--mincontiglen 500 --compliant --locustag locus_tag --centre STAPHB"
params.roary_options              = ""
params.roary_min_genes            = 1500
params.snp_dists_options          = "-c"
```
## Using an outgroup
The default workflow of Grandeur is to add in all the fastani top hits to the subsequent steps of the phylogenetic analysis workflow. These top hits cannot always be predicted beforehand, which makes specifying an outgroup in iqtree2 difficult. If there is a desire to use an outgroup, there are two methods for this:
1. Use the default workflow with `params.fastani_include = true` and set the outgroup params to something that will fail (`params.iqtree2_outgroup = "doesntexist"`). This will cause the iqtree2 process to fail. The workflow can then be resumed with `-resume` and the correct `params.iqtree2_outgroup`.

2. Do not include the fastani top hits (`params.fastani_include = false`). Instead, use the contig files and other fasta files as input, and designate one of those inputs as the outgroup with `params.iqtree2_outgroup = "outgroup"`. The outgroup name would have to be consistent with the filename (i.e. "representative_genome.fasta" as an input file would be "representative_genome", without the ".fasta").



## Excluding other processes

Since this portion of the workflow is likely to have run after running the other portions of the workflow already, the other subworkflows can be skipped by setting `params.extras` to `false`. This will simplify the workflow to save time and computational resources.

```mermaid
---
Phylogenetic analysis
---
flowchart LR
A["contigs"] --> prokka
prokka --> roary
roary --> iqtree2
roary --> B["snp-dists"]
```

Relevant params ('params.extras' and 'params.msa' are changed from their default values):
```
params.extras                     = false
params.iqtree2_options            = "-t RANDOM -m GTR+F+I -bb 1000 -alrt 1000"
params.iqtree2_outgroup           = ""
params.msa                        = true
params.prokka_options             = "--mincontiglen 500 --compliant --locustag locus_tag --centre STAPHB"
params.roary_options              = ""
params.roary_min_genes            = 1500
params.snp_dists_options          = "-c"
```

## Visualizing the tree
It would be nice if an image of tree was automatically generated from this. Really nice. It has been difficult to find a container that creates a high-quality tree in a command line interface that automatically resizes the text and tree appropriately. (Although, we're always open to suggestions!) The phylogenetic tree found at 'grandeur/iqtree2/iqtree.treefile' or 'grandeur/iqtree2/iqtree.contree' can be visualized through multiple tools, such as [ggtree](https://yulab-smu.top/treedata-book/), [microreact](https://microreact.org/), or [itol](https://itol.embl.de/).

## Visualizing the SNP matrix
There is an included [python script](https://github.com/UPHL-BioNGS/Grandeur/blob/main/bin/HeatCluster.py) that will take the created SNP matrix, and create a pdf and png figure in 'grandeur/snp-dists/'.
