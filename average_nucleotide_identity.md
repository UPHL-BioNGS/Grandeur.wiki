# Average Nucleotide Identity (ANI)

One of the limiting factors of using FastANI is a requirement to use some sort of reference sequence. There are millions of bacterial genomes, however, and the definitions of a species is constantly being adjusted. To maintain a balance between stability and being up-to-date, Grandeur has three options in supplying references for FastANI.

Also, please note that mash and fastani have limitations on species identification. Many closely-related species, such as different 
_Salmonella enterica_ subspecies or E. coli and Shigella, may have top mash or fastani hits in a closely related subtype as opposed to its own subtype.

## Option 1: 'params.current_datasets = true' (default)
Multiple processes in Grandeur have some sort of speciation aspect, including [mash](https://github.com/marbl/Mash), [blobtools](https://blobtools.readme.io/docs) (optional), and [kraken2](https://ccb.jhu.edu/software/kraken2/) (optional). The results from these processes are used to create a list of genomes to download from NCBI, which is then combined with a list of genomes to always include into a master list of genomes to download. The genomes in this master list are then downloaded during the workflow and used as the reference in [fastani](https://github.com/ParBLiSS/FastANI).

The default list of genomes to always include the genomes listed in [assets/genomes.txt](https://github.com/UPHL-BioNGS/Grandeur/blob/main/assets/genomes.txt) that have been relevant to sequencing at UPHL, and may include more than or not enough genomes for the purposes of the **End User**. The **End User** can supply an alternative list with 'params.genome_references' with the format being a tab delimited file like the following:
```
Accession	Species_genus
GCF_008632635.1	Acinetobacter_baumannii
GCF_016576965.1	Acinetobacter_bereziniae
GCF_002055515.1	Acinetobacter_calcoaceticus
GCF_002370525.2	Acinetobacter_guillouiae
GCF_003323815.1	Acinetobacter_haemolyticus
GCF_018336855.1	Acinetobacter_junii 
``` 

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
Relevant params with their default values:
```
params.genome_references    = workflow.projectDir + "/assets/genomes.txt"
params.current_datasets     = true
params.datasets_max_genomes = 5
params.fastani_options      = "--matrix"
params.mash_max_hits        = 25
```

## Option 2: 'params.current_datasets = false' 
The default version keeps everything up-to-date with what is in NCBI but has some issues.
1. Some sort of internet connection is required
2. It can take some time to download

Thus, there are references included in Grandeur at [Grandeur/db/fastani_refs.tar.gz](https://github.com/UPHL-BioNGS/Grandeur/tree/main/db/fastani_refs.tar.gz) of many commonly sequenced organisms. Downloading genomes from NCBI can be skipped by setting 'params.current_datasets = false'. 

<details>
   <summary>The included genomes are </summary>
 
- GCF_008632635.1 Acinetobacter_baumannii
- GCF_000191145.1 Acinetobacter_pittii_PHEA-2
- GCF_001558935.2 Citrobacter_amalonaticus
- GCF_003812345.1 Citrobacter_freundii
- GCF_000018045.1 Citrobacter_koseri_ATCC_BAA-895
- GCF_900638065.1 Citrobacter_youngae
- GCF_002023665.2 Elizabethkingia_anophelis_R26
- GCF_007035805.1 Enterobacter_asburiae
- GCF_015137655.1 Enterobacter_bugandensis
- GCF_023702375.1 Enterobacter_cloacae
- GCF_019048625.1 Enterobacter_hormaechei
- GCF_000534275.1 Enterobacter_kobei
- GCF_007632255.1 Klebsiella_aerogenes
- GCF_015139575.1 Klebsiella_michiganensis
- GCF_003812925.1 Klebsiella_oxytoca
- GCF_000240185.1 Klebsiella_pneumoniae_subsp._pneumoniae_HS11286
- GCF_016415705.1 Klebsiella_quasipneumoniae
- GCF_009648975.1 Klebsiella_variicola
- GCF_902387845.1 Morganella_morganii
- GCF_003019925.1 Pluralibacter_gergoviae
- GCF_000069965.1 Proteus_mirabilis_HI4320
- GCF_003204135.1 Providencia_rettgeri
- GCF_023547145.1 Providencia_stuartii
- GCF_000006765.1 Pseudomonas_aeruginosa_PAO1
- GCF_901421005.1 Raoultella_ornithinolytica
- GCF_003516165.1 Serratia_marcescens
- GCF_900475405.1 Stenotrophomonas_maltophilia
</details>

If you would a like a reference genome to be included in this workflow, [please submit an issue](https://github.com/UPHL-BioNGS/Grandeur/issues).

```mermaid
---
Using static references supplied with Grandeur
---
flowchart LR
id5["Extract included references"] --> id6["FastANI"]

```
Relevant params. If not downloading genomes from NCBI, current_datasets must be set to false
```
params.current_datasets = false
params.fastani_options  = "--matrix"
```
## Option 3: 'params.current_datasets = false' and user-supplied fastani reference with 'params.fastani_ref'

We don't want to limit the End User to using our limited supply of genomes. The End User can create and maintain their own FastANI reference (more instructions on how to do that [here](https://github.com/UPHL-BioNGS/Grandeur/wiki/fastani)), and then use that as input with 'params.fastani_ref = <path_to_new_reference.tar.gz>'

```mermaid
---
Using static references supplied with Grandeur
---
flowchart LR
id5["Extract supplied references"] --> id6["FastANI"]

```

Relevant params (fastani_ref AND current_datasets must be changed from their default values):
```
params.fastani_ref      = "user_supplied_fastani_refs.tar.gz"
params.current_datasets = false
params.fastani_options  = "--matrix"
```