# Downloading the SYLPH Database

GRANDEUR can run SYLPH on assembled contigs, but there must be a provided SYLPH database. This database contains pre-sketched reference genomes (such as the GTDB) required for ultrafast taxonomic profiling and genome querying. The available databases for download can be found at https://sylph-docs.github.io/pre%E2%80%90built-databases/.

```bash
wget http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r226-c1000-dbv1.syldb
```

## Using the SYLPH database in GRANDEUR

Using the sylph_db parameter.
```bash
nextflow run UPHL-BioNGS/Grandeur --checkm2_db /path/to/extracted/CheckM2_database.dmnd
```