# Additional References

It is possible to add additional references for ANI comparison in GRANDEUR. 

When using the phylogenetic analysis workflow, the top hit from this list will be used in phylogenetic analysis. Read more about this process in the phylogenetic analysis [subworkflow](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis).

## Creating the input file

A list of FASTA files can be supplied to GRANEDUR with 'params.reference_genomes = <path_to_additional_reference_files.txt>'. For downstream analyses, the name of each FASTA file should be `${genus}_${species}_${accession}` where `genus` and `species` are the `genus` and `species` of the organism of the fasta file and the accession is any unique identifier (that does not collide with the names of the genomes already included in the workflow). These fasta files can also be compressed with '.gz'.

Example file (ref_list):
```
genomes/genus_species_coolorganism.fa
genomes/genus_species_another.fasta
genomes/genus_species_outgroup.fasta.gz
```

## Using Additional References in GRANDEUR

```bash
nextflow run UPHL-BioNGS/Grandeur --reference_genomes ref_list.txt
```
