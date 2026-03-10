# AVERAGE_NUCLEOTIDE_IDENTITY

After a few attempts to use other methods, Average Nucleotide Identity (ANI) seems to be the most robust in identifying isolate organisms. ANI calculates the genetic relatedness between assembled genomes and known reference genomes.

One of the limiting factors of using ANI is a requirement to use some sort of reference sequence. There are millions of available bacterial genomes, however, and the definitions of a species is constantly being adjusted. To maintain a balance between stability and being up-to-date, GRANDEUR has three options in supplying references for ANI prediction.

Also, please note that tools like MASH and SKANI have limitations on species identification. Many closely-related species, such as different 
_Salmonella enterica_ subspecies or E. coli and Shigella, may have top MASH or SKANI hits in a closely related subtype as opposed to its own subtype.


### Custom REFERENCE process

UPHL's cloud infrastructure is such that the GitHub repository for Grandeur must be less than 15 MB and any files must be supplied with the workflow as internet connectivity is cut off. Therefore, Grandeur's reference files are packages in a [docker container](https://hub.docker.com/r/staphb/grandeur_ref). This is the primary reason why Grandeur cannot run without some sort of container management system. Nothing substantial is run in the `REFERENCES` process.

## Option 1: Using the included reference (default)

If additional references are wanted, [please submit an issue](https://github.com/UPHL-BioNGS/Grandeur/issues).

```mermaid
---
Using static references supplied with Grandeur
---
flowchart LR
id5["Extract included references"] --> id6["SKANI"]

```

## Option 2: Downloading additional references from NCBI

For this option, set `params.current_datasets = true`. 

Multiple processes in Grandeur have some sort of speciation aspect, including [MASH](https://github.com/marbl/Mash), [SPESTIMATOR](https://github.com/erinyoung/Spestimator), [SYLPH](https://github.com/bluenote-1577/sylph) (optional), and [KRAKEN2](https://ccb.jhu.edu/software/kraken2/) (optional). The results from these processes are used to create a list of genomes to download from NCBI. The genomes in this list are then downloaded during the workflow and used as the reference in [SKANI](https://github.com/bluenote-1577/skani).

```mermaid
---
downloading similar genomes from NCBI
---
flowchart LR
id1["mash results"] --> id2["list of species"]
id3["kraken2 results"] --> id2
id4["sylph results"] --> id2
id8["spestimator results"] --> id2

id2 --> id5["download genomes with datasets"]
id5 --> id6["SKANI"]
id7["Extract included references"] --> id6
```

### Custom SPECIES process

`SPECIES` takes the information from `KRAKEN2`, `MASH`, `SYLPH`, and `SPESTIMATOR` to get a list of accessions and taxons for download. This is given it's own process since some of the files (especially from MASH) are very large and could overload the head node.

## Option 3: Adding references

Set `params.reference_genomes = <path/to/file/with/list/of/fastas>`

FASTA files from any source can be added to Grandeur with "params.reference_genomes". These fasta files can also be compressed with '.gz'.

```mermaid
---
Adding static references to Grandeur
---
flowchart LR
id5["List of Additional References"] --> id6["SKANI"]
id7["Extract included references"] --> id6

```

Example file (file_list.txt):
```
genomes/genus_species_cool.fa
genomes/genus_species_another.fasta
genomes/genus_species_outgroup.fasta.gz
```

The user-supplied reference genomes cannot match the filenames of any of the included genomes and must be unique from each other. Otherwise, there will be a duplicate filename input error.

More documentation about adding custom references can be found on the [references wiki page](https://github.com/UPHL-BioNGS/Grandeur/wiki/references).

## Relevant params with their default values:
```
# specifying a file that lists fasta files to include as references for ANI analysis
params.reference_genomes = null
# allowing the download of additional references from NCBI
params.current_datasets  = false
# skip this subworkflow when true
params.skip_extras       = false
```

## Included processes
- [DATASETS_SUMMARY](https://github.com/UPHL-BioNGS/Grandeur/wiki/datasets)
- [DATASETS_DOWNLOAD](https://github.com/UPHL-BioNGS/Grandeur/wiki/datasets)
- [REFERENCES](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity#custom-reference-process)
- [SKANI_SKETCH](https://github.com/UPHL-BioNGS/Grandeur/wiki/skani)
- [SKANI_DIST](https://github.com/UPHL-BioNGS/Grandeur/wiki/skani)
- [SPECIES](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity#custom-species-process)
- [SPESTIMATOR](https://github.com/UPHL-BioNGS/Grandeur/wiki/spestimator)