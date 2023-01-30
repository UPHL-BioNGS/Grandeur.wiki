# Custom FastANI References

It is possible to customize a FastANI database for using in Grandeur.

## Directions

1. All fasta files much in the directory `genomes` and be named `${genus}_${species}_${accession}.fna`.
2. Compress `genomes` with tar using something like 
```bash
tar -czvf fastani_refs.tar.gz genomes/
```

The script of how this is done for this repository can be found at [Grandeur/bin/new_fastani_ref.sh]()

Then set the `params.fastani_ref` parameter to your new compressed file and set `params.current_datasets` to `false` on the command line or in a config file.

```
params.current_datasets = false
params.fastani_ref = "/path/to/fastani_refs.tar.gz"
```