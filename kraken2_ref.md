# Downloading the KRAKEN2 Database

GRANDEUR can run KRAKEN2 on clean reads, but there must be a provided KRAKEN2 database. This database is approximately 8GB. A list of pre-made Kraken2 databases can be found and downloaded at [https://benlangmead.github.io/aws-indexes/k2](https://benlangmead.github.io/aws-indexes/k2)

```bash
# downloading the standard 8GB Kraken2 database
wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08_GB_20251015.tar.gz
# extracting the files
tar -zxvf k2_standard_08_GB_20251015.tar.gz
```

This will unpack the following files
```
├── database100mers.kmer_distrib
├── database150mers.kmer_distrib
├── database200mers.kmer_distrib
├── database250mers.kmer_distrib
├── database300mers.kmer_distrib
├── database50mers.kmer_distrib
├── database75mers.kmer_distrib
├── hash.k2d
├── inspect.txt
├── k2_standard_08_GB_20251015.tar.gz
├── ktaxonomy.tsv
├── library_report.tsv
├── names.dmp
├── nodes.dmp
├── opts.k2d
├── seqid2taxid.map
├── taxo.k2d
└── unmapped_accessions.txt
```

These files are not directly fed into GRANDEUR, instead the **directory** these are in is used instead.

## Using the KRAKEN2 database in GRANDEUR

Using the kraken2_db parameter.

```bash
nextflow run UPHL-BioNGS/Grandeur --kraken2_db /path/to/extracted/kraken2_database/directory
```

