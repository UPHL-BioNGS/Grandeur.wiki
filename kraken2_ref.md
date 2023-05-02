# Custom Kraken2 databases

A list of pre-made Kraken2 databases can be found and downloaded at [https://benlangmead.github.io/aws-indexes/k2](https://benlangmead.github.io/aws-indexes/k2)

```bash
# downloading the Kraken2 database
wget https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08gb_20230314.tar.gz
# extracting the files
tar -zxvf k2_standard_08gb_20221209.tar.gz
```

Then set the `params.kraken2_db` parameter to your new directory on the command line, or in a config file.
```bash
params.kraken2_db = '/path/to/kraken2_db'
```
