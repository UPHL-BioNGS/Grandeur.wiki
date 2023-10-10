# Average Nucleotide Identity (ANI)

One of the limiting factors of using FastANI is a requirement to use some sort of reference sequence. There are millions of available bacterial genomes, however, and the definitions of a species is constantly being adjusted. To maintain a balance between stability and being up-to-date, Grandeur has three options in supplying references for FastANI.

Also, please note that mash and fastani have limitations on species identification. Many closely-related species, such as different 
_Salmonella enterica_ subspecies or E. coli and Shigella, may have top mash or fastani hits in a closely related subtype as opposed to its own subtype.

## Option 1: 'params.current_datasets = false' (default)
The downloading fasta files of reference genomes from NCBI has some issues.
1. Some sort of internet connection is required
2. It can take some time to download

Thus, there are references included in Grandeur at [Grandeur/db/](https://github.com/UPHL-BioNGS/Grandeur/tree/main/db/) of many commonly sequenced organisms. Downloading genomes from NCBI can be skipped by setting 'params.current_datasets = false'. 

If you would a like a reference genome to be included in this workflow, [please submit an issue](https://github.com/UPHL-BioNGS/Grandeur/issues).

```mermaid
---
Using static references supplied with Grandeur
---
flowchart LR
id5["Extract included references"] --> id6["FastANI"]

```
Relevant params with their default values.
```
params.current_datasets = false
params.fastani_options  = "--matrix"
```

## Option 2: 'params.current_datasets = true'
Multiple processes in Grandeur have some sort of speciation aspect, including [mash](https://github.com/marbl/Mash), [blobtools](https://blobtools.readme.io/docs) (optional), and [kraken2](https://ccb.jhu.edu/software/kraken2/) (optional). The results from these processes are used to create a list of genomes to download from NCBI, which is then combined with a list of genomes to always include into a master list of genomes to download. The genomes in this master list are then downloaded during the workflow and used as the reference in [fastani](https://github.com/ParBLiSS/FastANI).

```mermaid
---
downloading similar genomes from NCBI
---
flowchart LR
id1["mash results"] --> id2["list of species"]
id3["kraken2 results"] --> id2
id4["blobtools results"] --> id2
id2 --> id5["download genomes with datasets"]
id5 --> id6["FastANI"]
id7["genome_references"] --> id2


```
Relevant params with their default values and params.current_datasets set to 'true':
```
params.current_datasets     = true
params.datasets_max_genomes = 5
params.fastani_options      = "--matrix"
params.mash_max_hits        = 25
```

## Option 3: 'params.current_datasets = false' and user-supplied references with 'params.fastani_ref'

We don't want to limit the End User to using our limited supply of genomes or the way downloading genomes from NCBI datasets is set up. The End User can add their own fasta files with 'params.fastani_ref = <path_to_new_reference.fasta>'. These fasta files can also be compressed with '.gz'.

```mermaid
---
Using static references supplied with Grandeur
---
flowchart LR
id5["Extract supplied references"] --> id6["FastANI"]

```

If there are multiple fasta files to upload, list the full or relative path of each separated by a comma.

Another option is to provide a file with the paths to each fasta file and read that in with params.fastani_ref_list.


Example file (file_list.txt):
```
genomes/genus_species_cool.fa
genomes/genus_species_another.fasta
genomes/genus_species_outgroup.fasta.gz
```

The user-supplied reference genomes cannot match the filenames of any of the included genomes and must be unique from each other. Otherwise, there will be a duplicate filename input error.

Relevant params (fastani_ref AND current_datasets must be changed from their default values):
```
params.fastani_ref      = "genus_species_interesting.fasta,genus_species_cool.fna.gz"
params.fastani_ref_line = "file_list.txt"
params.current_datasets = false
params.fastani_options  = "--matrix"
```

More documentation about adding custom fastani references can be found on the [fastani wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/fastani).