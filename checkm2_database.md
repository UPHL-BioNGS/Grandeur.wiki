# Downloading the CheckM2 Database

GRANDEUR can run CHECKM2 on assembled contigs, but there must be a provided CheckM2 database. This database is approximately 3GB (compressed) and contains the machine learning models and reference data required for metagenome-assembled genome (MAG) quality assessment.

Below are two methods for downloading the database, followed by instructions on how to supply it to a Nextflow command.

## Using the CheckM2 CLI (Standard Method)

An already-installed CHECKM2 can download the database file. This will automatically download and unpack the files to a directory.

```bash
checkm2 database --download --path /desired/path/for/CheckM2_database
```

## Direct Download from Zenodo (Recommended Alternative)

A CHECKM2 database can also be downloaded from zenodo. 

```bash
wget https://zenodo.org/records/14897628/files/checkm2_database.tar.gz
tar -xvzf checkm2_database.tar.gz
```

The database will be something like `$(pwd)/CheckM2_database/uniref100.KO.1.dmnd` and the tar.gz file can be deleted.

## Using the CHECKM2 database in GRANDEUR
Using the checkm2_db parameter.

```bash
nextflow run UPHL-BioNGS/Grandeur --checkm2_db /path/to/extracted/CheckM2_database.dmnd
```