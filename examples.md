# Example Usage

## On the command line
Here are some common use-cases and what command line usage would look like

```bash
# fresh reads after a MiSeq run completes

# reads went through PHOENIX, and now the contig files are going to go through Grandeur

# just de novo alignment on fastq files

# msa


```

## In the config file

```bash
nextflow run UPHL-BioNGS/Grandeur -c config_file
```

Config file 1: fresh reads after a MiSeq run using Singularity
```
```

Config file 2: fasta files using Docker
```
```

## Examples of command line usage
Phew! With all of that out of the way, what does it look like on the command line?

```
# vanilla (uses refseq 77 with mash, downloads genomes from NCBI)
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>

# without downloading genomes from NCBI (uses refseq 77 with mash)
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read reads --current_datasets false

# running on a collection of fastq files and fasta files that will be placed in a phylogenetic tree
# (will download genomes from NCBI and add the FastANI top hit to tree building)
nextflow run UPHL-BioNGS/Grandeur -profile singularity,msa --reads reads --fastas fastas

# only wanting to create a tree for some fastas
nextflow run UPHL-BioNGS/Grandeur -profile singularity,just_msa --fasta fastas --iqtree2_outgroup outgroup
```


Config file 3: relatedness without any of the fastani matches
```
```