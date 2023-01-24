Welcome to the Grandeur wiki! 

# The Problem

All "good" bioinformatic tools and workflows are trying to solve a problem. At UPHL, we ran into a problem that there was not a workflow that met our sequencing analysis needs for bacterial isolates. 

We needed a bioinformatic workflow to replace the bench experiments for
- E. coli O and H characterization
- Shigella CadA and IpaH characterization
- Vibrio speciation
- Salmonella serotyping

We also needed something to assist our local epidemiologists in outbreak investigations
- Species agnostic core genome alignment and phylogenetic trees
- SNP matrices
- AMR gene identification

Grandeur is species-agnostic at its core, although certain organisms undergo some species-specific processes. Future directions include speciation of unknown isolates. Our initial testing seemed promising, but we have not tested this use enough to make it widely available.

Grandeur includes a _de novo_ assembly workflow, but can also run on contig/fasta files generated from other workflows. Our most common files are those generated from PHOENIX, CDC's ARLN workflow, and DONUT FALLS, a UPHL-generated nanopore sequencing workflow.


# We have created pages with further explanation that is (hopefully) helpful:

[Installing nextflow and its dependencies](https://github.com/UPHL-BioNGS/Grandeur/wiki/Installation):
- [Nextflow](https://github.com/UPHL-BioNGS/Grandeur/wiki/Installation#nextflow)
- [Docker](https://github.com/UPHL-BioNGS/Grandeur/wiki/Installation#docker)
- [Singularity/Apptainer](https://github.com/UPHL-BioNGS/Grandeur/wiki/Installation#singularity)

[Using Grandeur]():
- with PHOENIX (or another workflow)
- without PHOENIX

[Subworkflow explanations]():
- [de_novo_alignment]()
- [information]()
- [blobtools]()
- [min_hash_distance]()
- [average_nucleotide_identity]()
- [kraken2]()
- [phylogenetic_analysis]()
- [report]()
- [test]()

[User supplied reference files and databases (optional)]():
- [fastani]()
- [blast]()
- [mash]()
- [kraken2]()

If you are running into bugs or other issues, please post in the [issues tracker](https://github.com/UPHL-BioNGS/Grandeur/issues).