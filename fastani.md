# Custom FastANI References

It is possible to customize a FastANI database for using in Grandeur.

## Directions

The End User can add their own fasta files with 'params.fastani_ref = <path_to_new_reference.fasta>'. These fasta files can also be compressed with '.gz'.

If there are multiple fasta files to upload, list the full or relative path of each separated by a comma. 
```
nextflow run UPHL-BioNGS/Grandeur -profile docker <other params> --fastani_ref genome1.fasta,genome2.fasta,genome3.fasta
```

Another option is to provide a file with the paths to each fasta file and read that in with params.fastani_ref_list.


Example file (file_list.txt):
```
genomes/cool_organism.fa
genomes/another_one.fasta
genomes/really_cool_one.fasta.gz
```

Using on the command line.

```
nextflow run UPHL-BioNGS/Grandeur -profile docker <other params> --fastani_ref_list file_list.txt)
```

WARNING : The user-supplied reference genomes cannot match the filenames of any of the included genomes and must be unique from each other. Otherwise, there will be a duplicate filename input error.



```
params.fastani_ref      = "/path/to/references.fasta"
params.fastani_ref_list = "/path/to/file/with/names/of/reference/fastas"
```