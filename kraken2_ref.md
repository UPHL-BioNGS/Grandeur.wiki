# Downloading the KRAKEN2 Database

GRANDEUR can run KRAKEN2 on clean reads, but there must be a provided KRAKEN2 database. This database is approximately 8GB. A list of pre-made Kraken2 databases can be found and downloaded at [https://benlangmead.github.io/aws-indexes/k2](https://benlangmead.github.io/aws-indexes/k2)

```bash
# downloading the standard 8GB Kraken2 database
wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08_GB_20251015.tar.gz
# extracting the files
tar -zxvf k2_standard_08_GB_20251015.tar.gz
```

## Using the KRAKEN2 database in GRANDEUR

Using the kraken2_db parameter.

```bash
nextflow run UPHL-BioNGS/Grandeur --kraken2_db /path/to/extracted/kraken2_database/directory
```

