# Example Usage

There are a lot of ways to use Grandeur, and sometimes the documentation is too much to read through. As such, we have collected some use-cases and how to run Grandeur with those options on both the command line and with a config file.

## Default workflow from fastq files in a directory using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```

## Default workflow from fastq files using a sample sheet and singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```

## Default workflow from fasta files using docker
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Default workflow from fastq and fasta files using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## running on a collection of fastq files and fasta files that will be placed in a phylogenetic tree
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## running on a collection of fasta files with a known outgroup that will be placed in a phylogenetic tree
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Using a Kraken2 database using docker
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Using a custom mash reference and Kraken2 database using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Using a custom fastani reference in phylogenetic analysis using docker
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## only wanting to create a tree for some fastas
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## without downloading genomes from NCBI (uses refseq 77 with mash)
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --read <path to reads>
```
### Config file:

sample.config
```
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
