# Example Usage

There are a lot of ways to use Grandeur, and sometimes the documentation is too much to read through. As such, we have collected some use-cases and how to run Grandeur on both the command line and with a config file.

## General rules
It can be noticed that there are two main ways to specify a parameter with nextflow.

On the command line it looks like
```
nextflow run <workflow> --<name of param> <value of parameter>
```

In a config file it looks like
sample.config
```
params.<name of param> = '<value of parameter>'
```
And then the config file is specified with `-c` on the command line.
```
nextflow run <workflow> -c sample.config
```
Table of contents:
- [Example 1](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-1)
- [Example 2](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-2)
- [Example 3](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-3)
- [Example 4](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-4)
- [Example 5](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-5)
- [Example 6](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-6)
- [Example 7](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-7)
- [Example 8](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-8)
- [Example 9](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-9)
- [Example 10](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-10)
- [Example 11](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-11)
- [Example 12](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-12)
- [Example 13](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples#example-13)

## Example 1
Default workflow from fastq files in a directory named 'reads' using singularity

### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --reads reads
```
### Config file:

sample.config
```
params.reads                    = 'reads'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```

## Example 2

Default workflow from fastq files using a sample sheet and docker
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile docker --sample_sheet sample_sheet.csv
```
### Config file:

sample.config
```
params.sample_sheet             = "sample_sheet.csv"
docker.enabled                  = true
docker.runOptions               = '-u \$(id -u):\$(id -g)'
docker.sudo                     = false
docker.temp                     = /tmp
docker.remove                   = true
docker.registry                 = ''
docker.fixOwnership             = true
docker.engineOptions            = ''
docker.mountFlags               = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```

## Example 3


Default workflow from fasta files in a directory named 'fastas' using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --fastas fastas
```
### Config file:

sample.config
```
params.fastas                   = 'fastas'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Default workflow from fastq in a directory named 'fastq' and fasta files in a different directory named 'contigs' using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --reads reads --fastas contigs
```
### Config file:

sample.config
```
params.reads                    = 'reads'
params.fastas                   = 'contigs'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 4

running on a collection of fastq files from a sample sheet named 'sampleSheet.csv' and a fasta file downloaded from NCBI in a directory named 'reference' that will be placed in a phylogenetic tree using singularity
### Command line:
```bash
# with a profile
nextflow run UPHL-BioNGS/Grandeur -profile singularity,msa --sample_sheet sampleSheet.csv --fastas reference
# listing the relevant parameter
nextflow run UPHL-BioNGS/Grandeur -profile singularity,msa --sample_sheet sampleSheet.csv --fastas reference --msa true
```
### Config file:

sample.config
```
params.sample_sheet             = 'sampleSheet.csv'
params.fastas                   = 'reference'
params.msa                      = true
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 5


running on a collection of fasta files in directory 'fastas' with a known outgroup with a base filename of 'GCA_008632635.1.fna' that will be placed in a phylogenetic tree using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity,msa --fastas fastas --iqtree2_outgroup GCA_008632635.1
```
### Config file:

sample.config
```
params.fastas                   = 'fastas'
params.iqtree2_outgroup         = 'GCA_008632635.1'
params.msa                      = true
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 6


Specifying a Kraken2 database in a directory named 'database' to use on reads specified by a sample sheet named 'sampleSheet.csv' using docker
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile docker --sample_sheet sampleSheet.csv --kraken2_db database
```
### Config file:

sample.config
```
params.kraken2_db               = 'database'
params.sample_sheet             = 'sampleSheet.csv'
docker.enabled                  = true
docker.runOptions               = '-u \$(id -u):\$(id -g)'
docker.sudo                     = false
docker.temp                     = /tmp
docker.remove                   = true
docker.registry                 = ''
docker.fixOwnership             = true
docker.engineOptions            = ''
docker.mountFlags               = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 7


Using a custom mash reference file named 'refseqv215_mash_reference.msh' and Kraken2 database in a directory named 'database' for fasta files in a directory named 'fastas' using singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --fastas fastas --kraken2_db database --mash_db refseqv215_mash_reference.msh
```
### Config file:

sample.config
```
params.mash_db                  = 'refseqv215_mash_reference.msh'
params.kraken2_db               = 'database'
params.fastas                   = 'fastas'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 8

Adding a genome 'cool_genome.fasta' to the fastani references to be run with fasta files in a directory named 'contigs' including phylogenetic analysis and using singularity for container management
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --fastas contigs --msa true --fastani_ref  cool_genome.fasta --current_datasets false
```
### Config file:

sample.config
```
params.msa                      = true
params.fastas                   = 'contigs'
params.fastani_ref              = 'cool_genome.fasta'
params.current_datasets         = false
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 9

Skipping all "non-essential" processes while creating a phylogenetic tree for some fastas in a directory named 'contigs' using singularity
### Command line:
```bash
# using a profile
nextflow run UPHL-BioNGS/Grandeur -profile singularity,just_msa --fastas contigs
# specifying the params on the command line
nextflow run UPHL-BioNGS/Grandeur -profile singularity --fastas contigs --extras false --msa true

```
### Config file:

sample.config
```
params.msa                      = true
params.extras                   = false
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```
## Example 10


Using included FastANI reference (required when running this workflow without connection) and a sample sheet named 'sampleSheet.csv' with singularity. 
This includes skipping downloading genomes from NCBI.
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --sample_sheet sampleSheet.csv --current_datasets false
```

### Config file:

sample.config
```
params.current_datasets         = false
params.sample_sheet             = 'sampleSheet.csv'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```

## Using the latest genomes in NCBI genomes and a sample sheet named 'sampleSheet.csv' with singularity. 
This includes skipping downloading genomes from NCBI.
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --sample_sheet sampleSheet.csv --current_datasets true
```

### Config file:

sample.config
```
params.current_datasets         = true
params.sample_sheet             = 'sampleSheet.csv'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```


## Example 11


Changing where the final files are using a sample sheet and singularity
### Command line:
```bash
nextflow run UPHL-BioNGS/Grandeur -profile singularity --sample_sheet sampleSheet.csv --outdir new_directory
```
### Config file:

sample.config
```
params.sample_sheet             = 'sampleSheet.csv'
params.outdir                   = 'new_directory'
singularity.enabled             = true
singularity.autoMounts          = true
singularity.runOptions          = ''
singularity.engineOptions       = ''
singularity.cacheDir            = ''
```
Using the config file
```bash
nextflow run UPHL-BioNGS/Grandeur -c sample.config
```