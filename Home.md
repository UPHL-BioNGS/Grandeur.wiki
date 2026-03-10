# Running Grandeur

Grandeur is a nextflow workflow for working with bacterial isolates in a public health setting.

## Quickstart

See [USAGE](https://github.com/UPHL-BioNGS/Grandeur/wiki/USAGE) for more information and [Examples](https://github.com/UPHL-BioNGS/Grandeur/wiki/examples) for examples.

```bash
nextflow run UPHL-BioNGS/Grandeur -profile docker --sample_sheet sample_sheet.csv
```

## The Problem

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
- Isolate identification

Grandeur is species-agnostic at its core, although certain organisms undergo some species-specific processes.

Grandeur includes a _de novo_ assembly workflow, but can also run on contig/fasta files generated from other workflows. Our most common files are those generated from [PHOENIX](https://github.com/CDCgov/phoenix), [DONUT FALLS](https://github.com/UPHL-BioNGS/Donut_Falls), or downloaded from NCBI.

More information about using Grandeur and what its subworkflows do can be found in this Wiki.

If you are running into bugs or other issues, please post in the [issues tracker](https://github.com/UPHL-BioNGS/Grandeur/issues).

## All parameters and their default values
```
  outdir = "grandeur"

  // Input options
  reads                = null
  fastas               = null
  input                = null
  sample_sheet         = params.input
  fasta_list           = null

  // external files
  kraken2_db           = null
  checkm2_db           = null
  mash_db              = null
  sylph_db             = null
  reference_genomes    = null

  // for downloading from databases
  sra_accessions       = []
  genome_accessions    = []

  // thresholds and other params
  minimum_reads        = 10000
  min_core_genes       = 500
  min_core_per         = 0.5

  // subworkflow flags
  current_datasets     = false
  skip_extras          = false
  exclude_top_hit      = false
  msa                  = false

  // specifying the core workflow
  aligner              = 'panaroo'
  annotator            = 'bakta'

  // for qc
  genome_sizes         = null
```

Further information on each of these params and how they affect the workflow are on different pages of the wiki.
- [params.outdir](https://github.com/UPHL-BioNGS/Grandeur/wiki#final-file-structure)
- [params.reads](https://github.com/UPHL-BioNGS/Grandeur/wiki/USAGE#paired-end-fastqgz-ending-with-fastq-fastqgz-fq-or-fqgz-reads-in-a-directory-named-directoryreads)
- [params.fastas](https://github.com/UPHL-BioNGS/Grandeur/wiki/USAGE#fasta-files)
- [params.sample_sheet](https://github.com/UPHL-BioNGS/Grandeur/wiki/USAGE#from-a-sample-sheet)
- [params.fasta_list](https://github.com/UPHL-BioNGS/Grandeur/wiki/USAGE#fasta-files)
- [params.kraken2_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/kraken2_ref#custom-kraken2-databases)
- [params.mash_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/mash#a-custom-mash-reference)
- [params.checkm2_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/checkm2_database)
- [params.sylph_db](https://github.com/UPHL-BioNGS/Grandeur/wiki/sylph_db)
- [params.reference_genomes](https://github.com/UPHL-BioNGS/Grandeur/wiki/references)
- [params.sra_accessions](https://github.com/UPHL-BioNGS/Grandeur/wiki/test#relevant-params-with-their-default-values)
- [params.genome_accessions](https://github.com/UPHL-BioNGS/Grandeur/wiki/test#relevant-params-with-their-default-values)
- [params.minimum_reads](https://github.com/UPHL-BioNGS/Grandeur/wiki/de_novo_alignment#relevant-params-with-their-default-values)
- [params.min_core_genes](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.min_per](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.current_datasets](https://github.com/UPHL-BioNGS/Grandeur/wiki/average_nucleotide_identity#relevant-params-with-their-default-values)
- [params.skip_extras](https://github.com/UPHL-BioNGS/Grandeur/wiki/subworkflows#relevant-params-with-their-default-values)
- [params.exclude_top_hit](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.msa](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.aligner](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.annotator](https://github.com/UPHL-BioNGS/Grandeur/wiki/phylogenetic_analysis)
- [params.genome_sizes](https://github.com/UPHL-BioNGS/Grandeur/wiki/report#relevant-params-with-their-default-values)


## Final file structure
A directory will produce files at `'grandeur'` in where the command was inputted, but this can also be adjusted with 'params.outdir' or '--outdir'.
```
grandeur/
├── amrfinder
│   ├── 82300018-UT-M70330-230725_amrfinder.txt
│   ├── Acinetobacter_GCF_008632635.1_amrfinder.txt
│   ├── amrfinderplus.txt
│   ├── burkholderia_GCF_009586235.1_amrfinder.txt
│   ├── cronobacter_GCF_001277215.2_amrfinder.txt
│   ├── ecoli_GCA_003019175.1_amrfinder.txt
│   ├── ecoli_GCA_009738455.1_amrfinder.txt
│   ├── ecoli_GCA_023823105.1_amrfinder.txt
│   ├── kleb_GCF_000240185.1_amrfinder.txt
│   ├── kleb_GCF_003812925.1_amrfinder.txt
│   ├── kleb_GCF_015139575.1_amrfinder.txt
│   ├── legionella_GCA_001753085.1_amrfinder.txt
│   ├── myco_GCF_000195955.2_amrfinder.txt
│   ├── Neisseria_GCA_022869645.1_amrfinder.txt
│   ├── Neisseria_GCF_005221285.1_amrfinder.txt
│   ├── Neisseria_GCF_005221305.1_amrfinder.txt
│   ├── ralstonia_GCF_021173085.1_amrfinder.txt
│   ├── salm_GCA_001652385.2_amrfinder.txt
│   ├── salm_GCA_013344545.1_amrfinder.txt
│   ├── salm_GCA_019710395.3_amrfinder.txt
│   ├── shinella_GCF_020883495.1_amrfinder.txt
│   ├── SRR11725329_amrfinder.txt
│   ├── SRR13643280_amrfinder.txt
│   ├── SRR14436834_amrfinder.txt
│   ├── SRR14634837_amrfinder.txt
│   ├── SRR7738178_amrfinder.txt
│   ├── SRR7889058_amrfinder.txt
│   ├── strep1_GCA_001412635.1_amrfinder.txt
│   ├── strep1_GCA_016724885.1_amrfinder.txt
│   ├── strep1_GCA_900475035.1_amrfinder.txt
│   ├── streppneumo_GCA_000221985.1_amrfinder.txt
│   ├── streppneumo_GCA_002076835.1_amrfinder.txt
│   ├── vibrio_GCA_002953375.1_amrfinder.txt
│   ├── vibrio_GCA_004355205.1_amrfinder.txt
│   ├── vibrio_GCA_009665315.1_amrfinder.txt
│   ├── vibrio_GCA_009665515.2_amrfinder.txt
│   └── vibrio_GCA_009763645.1_amrfinder.txt
├── checkm2
│   ├── 82300018-UT-M70330-230725
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── 82300018-UT-M70330-230725_contigs.faa
│   │   └── quality_report.tsv
│   ├── Acinetobacter_GCF_008632635.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── Acinetobacter_GCF_008632635.1.faa
│   │   └── quality_report.tsv
│   ├── burkholderia_GCF_009586235.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── burkholderia_GCF_009586235.1.faa
│   │   └── quality_report.tsv
│   ├── checkm2_summary.tsv
│   ├── cronobacter_GCF_001277215.2
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── cronobacter_GCF_001277215.2.faa
│   │   └── quality_report.tsv
│   ├── ecoli_GCA_003019175.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── ecoli_GCA_003019175.1.faa
│   │   └── quality_report.tsv
│   ├── ecoli_GCA_009738455.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── ecoli_GCA_009738455.1.faa
│   │   └── quality_report.tsv
│   ├── ecoli_GCA_023823105.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── ecoli_GCA_023823105.1.faa
│   │   └── quality_report.tsv
│   ├── kleb_GCF_000240185.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── kleb_GCF_000240185.1.faa
│   │   └── quality_report.tsv
│   ├── kleb_GCF_003812925.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── kleb_GCF_003812925.1.faa
│   │   └── quality_report.tsv
│   ├── kleb_GCF_015139575.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── kleb_GCF_015139575.1.faa
│   │   └── quality_report.tsv
│   ├── legionella_GCA_001753085.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── legionella_GCA_001753085.1.faa
│   │   └── quality_report.tsv
│   ├── myco_GCF_000195955.2
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── myco_GCF_000195955.2.faa
│   │   └── quality_report.tsv
│   ├── Neisseria_GCA_022869645.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── Neisseria_GCA_022869645.1.faa
│   │   └── quality_report.tsv
│   ├── Neisseria_GCF_005221285.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── Neisseria_GCF_005221285.1.faa
│   │   └── quality_report.tsv
│   ├── Neisseria_GCF_005221305.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── Neisseria_GCF_005221305.1.faa
│   │   └── quality_report.tsv
│   ├── ralstonia_GCF_021173085.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── ralstonia_GCF_021173085.1.faa
│   │   └── quality_report.tsv
│   ├── salm_GCA_001652385.2
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── salm_GCA_001652385.2.faa
│   │   └── quality_report.tsv
│   ├── salm_GCA_013344545.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── salm_GCA_013344545.1.faa
│   │   └── quality_report.tsv
│   ├── salm_GCA_019710395.3
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── salm_GCA_019710395.3.faa
│   │   └── quality_report.tsv
│   ├── shinella_GCF_020883495.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── shinella_GCF_020883495.1.faa
│   │   └── quality_report.tsv
│   ├── SRR11725329
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR11725329_contigs.faa
│   │   └── quality_report.tsv
│   ├── SRR13643280
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR13643280_contigs.faa
│   │   └── quality_report.tsv
│   ├── SRR14436834
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR14436834_contigs.faa
│   │   └── quality_report.tsv
│   ├── SRR14634837
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR14634837_contigs.faa
│   │   └── quality_report.tsv
│   ├── SRR7738178
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR7738178_contigs.faa
│   │   └── quality_report.tsv
│   ├── SRR7889058
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── SRR7889058_contigs.faa
│   │   └── quality_report.tsv
│   ├── strep1_GCA_001412635.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── strep1_GCA_001412635.1.faa
│   │   └── quality_report.tsv
│   ├── strep1_GCA_016724885.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── strep1_GCA_016724885.1.faa
│   │   └── quality_report.tsv
│   ├── strep1_GCA_900475035.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── strep1_GCA_900475035.1.faa
│   │   └── quality_report.tsv
│   ├── streppneumo_GCA_000221985.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── streppneumo_GCA_000221985.1.faa
│   │   └── quality_report.tsv
│   ├── streppneumo_GCA_002076835.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── streppneumo_GCA_002076835.1.faa
│   │   └── quality_report.tsv
│   ├── vibrio_GCA_002953375.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── vibrio_GCA_002953375.1.faa
│   │   └── quality_report.tsv
│   ├── vibrio_GCA_004355205.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── vibrio_GCA_004355205.1.faa
│   │   └── quality_report.tsv
│   ├── vibrio_GCA_009665315.1
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── vibrio_GCA_009665315.1.faa
│   │   └── quality_report.tsv
│   ├── vibrio_GCA_009665515.2
│   │   ├── checkm2.log
│   │   ├── diamond_output
│   │   │   └── DIAMOND_RESULTS.tsv
│   │   ├── protein_files
│   │   │   └── vibrio_GCA_009665515.2.faa
│   │   └── quality_report.tsv
│   └── vibrio_GCA_009763645.1
│       ├── checkm2.log
│       ├── diamond_output
│       │   └── DIAMOND_RESULTS.tsv
│       ├── protein_files
│       │   └── vibrio_GCA_009763645.1.faa
│       └── quality_report.tsv
├── contigs
│   ├── 82300018-UT-M70330-230725_contigs.fa
│   ├── SRR11725329_contigs.fa
│   ├── SRR13643280_contigs.fa
│   ├── SRR14436834_contigs.fa
│   ├── SRR14634837_contigs.fa
│   ├── SRR7738178_contigs.fa
│   └── SRR7889058_contigs.fa
├── drprg
│   ├── drprg_summary.tsv
│   └── myco_GCF_000195955.2
│       ├── discover
│       │   ├── denovo_paths.txt
│       │   ├── denovo_sequences.fa
│       │   ├── discover.log
│       │   └── myco_GCF_000195955.2
│       │       ├── denovo_paths.txt
│       │       ├── denovo_sequences.fa
│       │       ├── myco_GCF_000195955.2.filtered.sam
│       │       ├── pandora.consensus.fq.gz
│       │       └── pandora.pangraph.gfa
│       ├── kmer_covgs.txt
│       ├── kmer_probs.txt
│       ├── myco_GCF_000195955.2.drprg.bcf
│       ├── myco_GCF_000195955.2.drprg.json
│       ├── myco_GCF_000195955.2.filtered.sam
│       ├── pandora.consensus.fq.gz
│       ├── pandora_consensus.vcf
│       ├── pandora_genotyped.vcf
│       ├── pandora.log
│       └── pandora.pangraph.gfa
├── elgato
│   ├── elgato_summary.tsv
│   └── legionella_GCA_001753085.1
│       ├── identified_alleles.fna
│       ├── intermediate_outputs.txt
│       ├── possible_mlsts.txt
│       ├── report.json
│       └── run.log
├── emmtyper
│   ├── emmtyper_summary.tsv
│   ├── strep1_GCA_001412635.1_emmtyper.txt
│   ├── strep1_GCA_016724885.1_emmtyper.txt
│   └── strep1_GCA_900475035.1_emmtyper.txt
├── fastp
│   ├── 82300018-UT-M70330-230725_fastp.html
│   ├── 82300018-UT-M70330-230725_fastp.json
│   ├── SRR11725329_fastp.html
│   ├── SRR11725329_fastp.json
│   ├── SRR13643280_fastp.html
│   ├── SRR13643280_fastp.json
│   ├── SRR14436834_fastp.html
│   ├── SRR14436834_fastp.json
│   ├── SRR14634837_fastp.html
│   ├── SRR14634837_fastp.json
│   ├── SRR7738178_fastp.html
│   ├── SRR7738178_fastp.json
│   ├── SRR7889058_fastp.html
│   └── SRR7889058_fastp.json
├── fastqc
│   ├── 82300018-UT-M70330-230725_S8_L001_R1_001_fastqc.html
│   ├── 82300018-UT-M70330-230725_S8_L001_R1_001_fastqc.zip
│   ├── 82300018-UT-M70330-230725_S8_L001_R2_001_fastqc.html
│   ├── 82300018-UT-M70330-230725_S8_L001_R2_001_fastqc.zip
│   ├── 82300018-UT-M70330-230725_summary.csv
│   ├── fastqc_summary.csv
│   ├── SRR11725329_1_fastqc.html
│   ├── SRR11725329_1_fastqc.zip
│   ├── SRR11725329_2_fastqc.html
│   ├── SRR11725329_2_fastqc.zip
│   ├── SRR11725329_summary.csv
│   ├── SRR13643280_1_fastqc.html
│   ├── SRR13643280_1_fastqc.zip
│   ├── SRR13643280_2_fastqc.html
│   ├── SRR13643280_2_fastqc.zip
│   ├── SRR13643280_summary.csv
│   ├── SRR14436834_1_fastqc.html
│   ├── SRR14436834_1_fastqc.zip
│   ├── SRR14436834_2_fastqc.html
│   ├── SRR14436834_2_fastqc.zip
│   ├── SRR14436834_summary.csv
│   ├── SRR14634837_1_fastqc.html
│   ├── SRR14634837_1_fastqc.zip
│   ├── SRR14634837_2_fastqc.html
│   ├── SRR14634837_2_fastqc.zip
│   ├── SRR14634837_summary.csv
│   ├── SRR7738178_1_fastqc.html
│   ├── SRR7738178_1_fastqc.zip
│   ├── SRR7738178_2_fastqc.html
│   ├── SRR7738178_2_fastqc.zip
│   ├── SRR7738178_summary.csv
│   ├── SRR7889058_1_fastqc.html
│   ├── SRR7889058_1_fastqc.zip
│   ├── SRR7889058_2_fastqc.html
│   ├── SRR7889058_2_fastqc.zip
│   └── SRR7889058_summary.csv
├── grandeur_summary.tsv
├── grandeur_summary.txt
├── kaptive
│   ├── kaptive_summary.txt
│   ├── vibrio_GCA_002953375.1_table.txt
│   ├── vibrio_GCA_002953375.1_VibrioPara_Kaptivedb_K.txt
│   ├── vibrio_GCA_002953375.1_VibrioPara_Kaptivedb_O.txt
│   ├── vibrio_GCA_004355205.1_table.txt
│   ├── vibrio_GCA_004355205.1_VibrioPara_Kaptivedb_K.txt
│   ├── vibrio_GCA_004355205.1_VibrioPara_Kaptivedb_O.txt
│   ├── vibrio_GCA_009665315.1_table.txt
│   ├── vibrio_GCA_009665315.1_VibrioPara_Kaptivedb_K.txt
│   ├── vibrio_GCA_009665315.1_VibrioPara_Kaptivedb_O.txt
│   ├── vibrio_GCA_009665515.2_table.txt
│   ├── vibrio_GCA_009665515.2_VibrioPara_Kaptivedb_K.txt
│   ├── vibrio_GCA_009665515.2_VibrioPara_Kaptivedb_O.txt
│   ├── vibrio_GCA_009763645.1_table.txt
│   ├── vibrio_GCA_009763645.1_VibrioPara_Kaptivedb_K.txt
│   └── vibrio_GCA_009763645.1_VibrioPara_Kaptivedb_O.txt
├── kleborate
│   ├── kleb_GCF_000240185.1
│   │   ├── klebsiella_pneumo_complex_hAMRonization_output.txt
│   │   └── klebsiella_pneumo_complex_output.txt
│   ├── kleb_GCF_003812925.1
│   │   └── klebsiella_oxytoca_complex_output.txt
│   ├── kleb_GCF_015139575.1
│   │   └── klebsiella_oxytoca_complex_output.txt
│   ├── kleborate_results.tsv
│   └── SRR14634837
│       ├── klebsiella_pneumo_complex_hAMRonization_output.txt
│       └── klebsiella_pneumo_complex_output.txt
├── kraken2
│   ├── 82300018-UT-M70330-230725_kraken2_report.txt
│   ├── kraken2_summary.csv
│   ├── SRR11725329_kraken2_report.txt
│   ├── SRR13643280_kraken2_report.txt
│   ├── SRR14436834_kraken2_report.txt
│   ├── SRR14634837_kraken2_report.txt
│   ├── SRR7738178_kraken2_report.txt
│   └── SRR7889058_kraken2_report.txt
├── logs
│   ├── GRANDEUR:AVERAGE_NUCLEOTIDE_IDENTITY:SKANI_DIST
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:DE_NOVO_ALIGNMENT:FASTP
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:DE_NOVO_ALIGNMENT:SPADES
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:QUALITY_ASSESSMENT:AMRFINDER
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:QUALITY_ASSESSMENT:CHECKM2
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:QUALITY_ASSESSMENT:FASTQC
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:QUALITY_ASSESSMENT:PLASMIDFINDER
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:QUALITY_ASSESSMENT:QUAST
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:REPORT:MULTIQC
│   │   └── GRANDEUR:REPORT:MULTIQC.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:DRPRG
│   │   └── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:ELGATO
│   │   └── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:EMMTYPER
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:KAPTIVE
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:KLEBORATE
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:MYKROBE
│   │   └── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:NGMASTER
│   │   └── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:PBPTYPER
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:SEQSERO2
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:SEQSERO2S
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:SEROTYPEFINDER
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:SUBTYPING:SHIGAPASS
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:TAXONOMIC_PROFILING:KRAKEN2
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   ├── GRANDEUR:TAXONOMIC_PROFILING:MASH_DIST
│   │   ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   │   └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│   └── GRANDEUR:TAXONOMIC_PROFILING:SYLPH
│       ├── 82300018-UT-M70330-230725.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── Acinetobacter_GCF_008632635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── burkholderia_GCF_009586235.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── cronobacter_GCF_001277215.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── ecoli_GCA_003019175.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── ecoli_GCA_009738455.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── ecoli_GCA_023823105.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── kleb_GCF_000240185.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── kleb_GCF_003812925.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── kleb_GCF_015139575.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── legionella_GCA_001753085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── myco_GCF_000195955.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── Neisseria_GCA_022869645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── Neisseria_GCF_005221285.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── Neisseria_GCF_005221305.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── ralstonia_GCF_021173085.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── salm_GCA_001652385.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── salm_GCA_013344545.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── salm_GCA_019710395.3.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── shinella_GCF_020883495.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR11725329.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR13643280.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR14436834.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR14634837.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR7738178.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── SRR7889058.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── strep1_GCA_001412635.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── strep1_GCA_016724885.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── strep1_GCA_900475035.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── streppneumo_GCA_000221985.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── streppneumo_GCA_002076835.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── vibrio_GCA_002953375.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── vibrio_GCA_004355205.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── vibrio_GCA_009665315.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       ├── vibrio_GCA_009665515.2.bc5fa987-e46a-4702-903c-239617fc0eff.log
│       └── vibrio_GCA_009763645.1.bc5fa987-e46a-4702-903c-239617fc0eff.log
├── mash
│   ├── 82300018-UT-M70330-230725.mashdist.txt
│   ├── 82300018-UT-M70330-230725.mashscreen.txt
│   ├── Acinetobacter_GCF_008632635.1.mashdist.txt
│   ├── Acinetobacter_GCF_008632635.1.mashscreen.txt
│   ├── burkholderia_GCF_009586235.1.mashdist.txt
│   ├── burkholderia_GCF_009586235.1.mashscreen.txt
│   ├── cronobacter_GCF_001277215.2.mashdist.txt
│   ├── cronobacter_GCF_001277215.2.mashscreen.txt
│   ├── ecoli_GCA_003019175.1.mashdist.txt
│   ├── ecoli_GCA_003019175.1.mashscreen.txt
│   ├── ecoli_GCA_009738455.1.mashdist.txt
│   ├── ecoli_GCA_009738455.1.mashscreen.txt
│   ├── ecoli_GCA_023823105.1.mashdist.txt
│   ├── ecoli_GCA_023823105.1.mashscreen.txt
│   ├── kleb_GCF_000240185.1.mashdist.txt
│   ├── kleb_GCF_000240185.1.mashscreen.txt
│   ├── kleb_GCF_003812925.1.mashdist.txt
│   ├── kleb_GCF_003812925.1.mashscreen.txt
│   ├── kleb_GCF_015139575.1.mashdist.txt
│   ├── kleb_GCF_015139575.1.mashscreen.txt
│   ├── legionella_GCA_001753085.1.mashdist.txt
│   ├── legionella_GCA_001753085.1.mashscreen.txt
│   ├── mashdist_summary.csv
│   ├── mash_err_summary.csv
│   ├── mashscreen_summary.txt
│   ├── myco_GCF_000195955.2.mashdist.txt
│   ├── myco_GCF_000195955.2.mashscreen.txt
│   ├── Neisseria_GCA_022869645.1.mashdist.txt
│   ├── Neisseria_GCA_022869645.1.mashscreen.txt
│   ├── Neisseria_GCF_005221285.1.mashdist.txt
│   ├── Neisseria_GCF_005221285.1.mashscreen.txt
│   ├── Neisseria_GCF_005221305.1.mashdist.txt
│   ├── Neisseria_GCF_005221305.1.mashscreen.txt
│   ├── ralstonia_GCF_021173085.1.mashdist.txt
│   ├── ralstonia_GCF_021173085.1.mashscreen.txt
│   ├── salm_GCA_001652385.2.mashdist.txt
│   ├── salm_GCA_001652385.2.mashscreen.txt
│   ├── salm_GCA_013344545.1.mashdist.txt
│   ├── salm_GCA_013344545.1.mashscreen.txt
│   ├── salm_GCA_019710395.3.mashdist.txt
│   ├── salm_GCA_019710395.3.mashscreen.txt
│   ├── shinella_GCF_020883495.1.mashdist.txt
│   ├── shinella_GCF_020883495.1.mashscreen.txt
│   ├── SRR11725329.mashdist.txt
│   ├── SRR11725329.mashscreen.txt
│   ├── SRR13643280.mashdist.txt
│   ├── SRR13643280.mashscreen.txt
│   ├── SRR14436834.mashdist.txt
│   ├── SRR14436834.mashscreen.txt
│   ├── SRR14634837.mashdist.txt
│   ├── SRR14634837.mashscreen.txt
│   ├── SRR7738178.mashdist.txt
│   ├── SRR7738178.mashscreen.txt
│   ├── SRR7889058.mashdist.txt
│   ├── SRR7889058.mashscreen.txt
│   ├── strep1_GCA_001412635.1.mashdist.txt
│   ├── strep1_GCA_001412635.1.mashscreen.txt
│   ├── strep1_GCA_016724885.1.mashdist.txt
│   ├── strep1_GCA_016724885.1.mashscreen.txt
│   ├── strep1_GCA_900475035.1.mashdist.txt
│   ├── strep1_GCA_900475035.1.mashscreen.txt
│   ├── streppneumo_GCA_000221985.1.mashdist.txt
│   ├── streppneumo_GCA_000221985.1.mashscreen.txt
│   ├── streppneumo_GCA_002076835.1.mashdist.txt
│   ├── streppneumo_GCA_002076835.1.mashscreen.txt
│   ├── vibrio_GCA_002953375.1.mashdist.txt
│   ├── vibrio_GCA_002953375.1.mashscreen.txt
│   ├── vibrio_GCA_004355205.1.mashdist.txt
│   ├── vibrio_GCA_004355205.1.mashscreen.txt
│   ├── vibrio_GCA_009665315.1.mashdist.txt
│   ├── vibrio_GCA_009665315.1.mashscreen.txt
│   ├── vibrio_GCA_009665515.2.mashdist.txt
│   ├── vibrio_GCA_009665515.2.mashscreen.txt
│   ├── vibrio_GCA_009763645.1.mashdist.txt
│   └── vibrio_GCA_009763645.1.mashscreen.txt
├── meningotype
│   ├── meningotype_summary.tsv
│   └── Neisseria_GCA_022869645.1.tsv
├── mlst
│   ├── 82300018-UT-M70330-230725_mlst.txt
│   ├── Acinetobacter_GCF_008632635.1_mlst.txt
│   ├── burkholderia_GCF_009586235.1_mlst.txt
│   ├── cronobacter_GCF_001277215.2_mlst.txt
│   ├── ecoli_GCA_003019175.1_mlst.txt
│   ├── ecoli_GCA_009738455.1_mlst.txt
│   ├── ecoli_GCA_023823105.1_mlst.txt
│   ├── kleb_GCF_000240185.1_mlst.txt
│   ├── kleb_GCF_003812925.1_mlst.txt
│   ├── kleb_GCF_015139575.1_mlst.txt
│   ├── legionella_GCA_001753085.1_mlst.txt
│   ├── mlst_summary.tsv
│   ├── myco_GCF_000195955.2_mlst.txt
│   ├── Neisseria_GCA_022869645.1_mlst.txt
│   ├── Neisseria_GCF_005221285.1_mlst.txt
│   ├── Neisseria_GCF_005221305.1_mlst.txt
│   ├── ralstonia_GCF_021173085.1_mlst.txt
│   ├── salm_GCA_001652385.2_mlst.txt
│   ├── salm_GCA_013344545.1_mlst.txt
│   ├── salm_GCA_019710395.3_mlst.txt
│   ├── shinella_GCF_020883495.1_mlst.txt
│   ├── SRR11725329_mlst.txt
│   ├── SRR13643280_mlst.txt
│   ├── SRR14436834_mlst.txt
│   ├── SRR14634837_mlst.txt
│   ├── SRR7738178_mlst.txt
│   ├── SRR7889058_mlst.txt
│   ├── strep1_GCA_001412635.1_mlst.txt
│   ├── strep1_GCA_016724885.1_mlst.txt
│   ├── strep1_GCA_900475035.1_mlst.txt
│   ├── streppneumo_GCA_000221985.1_mlst.txt
│   ├── streppneumo_GCA_002076835.1_mlst.txt
│   ├── vibrio_GCA_002953375.1_mlst.txt
│   ├── vibrio_GCA_004355205.1_mlst.txt
│   ├── vibrio_GCA_009665315.1_mlst.txt
│   ├── vibrio_GCA_009665515.2_mlst.txt
│   └── vibrio_GCA_009763645.1_mlst.txt
├── multiqc
│   ├── multiqc_data
│   │   ├── checkm2-first-table.txt
│   │   ├── fastp_filtered_reads_plot.txt
│   │   ├── fastp-insert-size-plot.txt
│   │   ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│   │   ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│   │   ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│   │   ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│   │   ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│   │   ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│   │   ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│   │   ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│   │   ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│   │   ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│   │   ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│   │   ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc_sequence_length_distribution_plot.txt
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   ├── kraken-top-n-plot_Class.txt
│   │   ├── kraken-top-n-plot_Domain.txt
│   │   ├── kraken-top-n-plot_Family.txt
│   │   ├── kraken-top-n-plot_Genus.txt
│   │   ├── kraken-top-n-plot_Kingdom.txt
│   │   ├── kraken-top-n-plot_Order.txt
│   │   ├── kraken-top-n-plot_Phylum.txt
│   │   ├── kraken-top-n-plot_Species.txt
│   │   ├── kraken-top-n-plot_Unclassified.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc_amrfinderplus.txt
│   │   ├── multiqc_checkm2.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_drprg.txt
│   │   ├── multiqc_elgato.txt
│   │   ├── multiqc_emmtyper.txt
│   │   ├── multiqc_fastp.txt
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_kaptive.txt
│   │   ├── multiqc_kleborate.txt
│   │   ├── multiqc_kraken.txt
│   │   ├── multiqc.log
│   │   ├── multiqc_mlst.txt
│   │   ├── multiqc_mykrobe.txt
│   │   ├── multiqc.parquet
│   │   ├── multiqc_pbptyper.txt
│   │   ├── multiqc_quast.txt
│   │   ├── multiqc_seqsero2.txt
│   │   ├── multiqc_serotypefinder.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── quast_num_contigs.txt
│   │   └── quast_table.txt
│   └── multiqc_report.html
├── mykrobe
│   ├── myco_GCF_000195955.2.csv
│   ├── myco_GCF_000195955.2.json
│   └── mykrobe_summary.csv
├── ngmaster
│   ├── Neisseria_GCA_022869645.1_ngmaster.csv
│   └── ngmaster_summary.csv
├── pbptyper
│   ├── pbptyper_summary.tsv
│   ├── streppneumo_GCA_000221985.1.tblastn.tsv
│   ├── streppneumo_GCA_000221985.1.tsv
│   ├── streppneumo_GCA_002076835.1.tblastn.tsv
│   └── streppneumo_GCA_002076835.1.tsv
├── pipeline_info
│   ├── execution_report_2026-03-10_14-05-50.html
│   ├── execution_timeline_2026-03-10_14-05-50.html
│   ├── execution_trace_2026-03-10_14-05-50.txt
│   └── pipeline_dag_2026-03-10_14-05-50.html
├── plasmidfinder
│   ├── 82300018-UT-M70330-230725
│   │   └── results_82300018-UT-M70330-230725_plasmidfinder.json
│   ├── Acinetobacter_GCF_008632635.1
│   │   └── results_Acinetobacter_GCF_008632635.1_plasmidfinder.json
│   ├── burkholderia_GCF_009586235.1
│   │   └── results_burkholderia_GCF_009586235.1_plasmidfinder.json
│   ├── cronobacter_GCF_001277215.2
│   │   └── results_cronobacter_GCF_001277215.2_plasmidfinder.json
│   ├── ecoli_GCA_003019175.1
│   │   └── results_ecoli_GCA_003019175.1_plasmidfinder.json
│   ├── ecoli_GCA_009738455.1
│   │   └── results_ecoli_GCA_009738455.1_plasmidfinder.json
│   ├── ecoli_GCA_023823105.1
│   │   └── results_ecoli_GCA_023823105.1_plasmidfinder.json
│   ├── kleb_GCF_000240185.1
│   │   └── results_kleb_GCF_000240185.1_plasmidfinder.json
│   ├── kleb_GCF_003812925.1
│   │   └── results_kleb_GCF_003812925.1_plasmidfinder.json
│   ├── kleb_GCF_015139575.1
│   │   └── results_kleb_GCF_015139575.1_plasmidfinder.json
│   ├── legionella_GCA_001753085.1
│   │   └── results_legionella_GCA_001753085.1_plasmidfinder.json
│   ├── myco_GCF_000195955.2
│   │   └── results_myco_GCF_000195955.2_plasmidfinder.json
│   ├── Neisseria_GCA_022869645.1
│   │   └── results_Neisseria_GCA_022869645.1_plasmidfinder.json
│   ├── Neisseria_GCF_005221285.1
│   │   └── results_Neisseria_GCF_005221285.1_plasmidfinder.json
│   ├── Neisseria_GCF_005221305.1
│   │   └── results_Neisseria_GCF_005221305.1_plasmidfinder.json
│   ├── plasmidfinder_result.json
│   ├── ralstonia_GCF_021173085.1
│   │   └── results_ralstonia_GCF_021173085.1_plasmidfinder.json
│   ├── salm_GCA_001652385.2
│   │   └── results_salm_GCA_001652385.2_plasmidfinder.json
│   ├── salm_GCA_013344545.1
│   │   └── results_salm_GCA_013344545.1_plasmidfinder.json
│   ├── salm_GCA_019710395.3
│   │   └── results_salm_GCA_019710395.3_plasmidfinder.json
│   ├── shinella_GCF_020883495.1
│   │   └── results_shinella_GCF_020883495.1_plasmidfinder.json
│   ├── SRR11725329
│   │   └── results_SRR11725329_plasmidfinder.json
│   ├── SRR13643280
│   │   └── results_SRR13643280_plasmidfinder.json
│   ├── SRR14436834
│   │   └── results_SRR14436834_plasmidfinder.json
│   ├── SRR14634837
│   │   └── results_SRR14634837_plasmidfinder.json
│   ├── SRR7738178
│   │   └── results_SRR7738178_plasmidfinder.json
│   ├── SRR7889058
│   │   └── results_SRR7889058_plasmidfinder.json
│   ├── strep1_GCA_001412635.1
│   │   └── results_strep1_GCA_001412635.1_plasmidfinder.json
│   ├── strep1_GCA_016724885.1
│   │   └── results_strep1_GCA_016724885.1_plasmidfinder.json
│   ├── strep1_GCA_900475035.1
│   │   └── results_strep1_GCA_900475035.1_plasmidfinder.json
│   ├── streppneumo_GCA_000221985.1
│   │   └── results_streppneumo_GCA_000221985.1_plasmidfinder.json
│   ├── streppneumo_GCA_002076835.1
│   │   └── results_streppneumo_GCA_002076835.1_plasmidfinder.json
│   ├── vibrio_GCA_002953375.1
│   │   └── results_vibrio_GCA_002953375.1_plasmidfinder.json
│   ├── vibrio_GCA_004355205.1
│   │   └── results_vibrio_GCA_004355205.1_plasmidfinder.json
│   ├── vibrio_GCA_009665315.1
│   │   └── results_vibrio_GCA_009665315.1_plasmidfinder.json
│   ├── vibrio_GCA_009665515.2
│   │   └── results_vibrio_GCA_009665515.2_plasmidfinder.json
│   └── vibrio_GCA_009763645.1
│       └── results_vibrio_GCA_009763645.1_plasmidfinder.json
├── quast
│   ├── 82300018-UT-M70330-230725_quast_report.tsv
│   ├── Acinetobacter_GCF_008632635.1_quast_report.tsv
│   ├── burkholderia_GCF_009586235.1_quast_report.tsv
│   ├── cronobacter_GCF_001277215.2_quast_report.tsv
│   ├── ecoli_GCA_003019175.1_quast_report.tsv
│   ├── ecoli_GCA_009738455.1_quast_report.tsv
│   ├── ecoli_GCA_023823105.1_quast_report.tsv
│   ├── kleb_GCF_000240185.1_quast_report.tsv
│   ├── kleb_GCF_003812925.1_quast_report.tsv
│   ├── kleb_GCF_015139575.1_quast_report.tsv
│   ├── legionella_GCA_001753085.1_quast_report.tsv
│   ├── myco_GCF_000195955.2_quast_report.tsv
│   ├── Neisseria_GCA_022869645.1_quast_report.tsv
│   ├── Neisseria_GCF_005221285.1_quast_report.tsv
│   ├── Neisseria_GCF_005221305.1_quast_report.tsv
│   ├── quast_contig_report.tsv
│   ├── quast_report.tsv
│   ├── ralstonia_GCF_021173085.1_quast_report.tsv
│   ├── salm_GCA_001652385.2_quast_report.tsv
│   ├── salm_GCA_013344545.1_quast_report.tsv
│   ├── salm_GCA_019710395.3_quast_report.tsv
│   ├── shinella_GCF_020883495.1_quast_report.tsv
│   ├── SRR11725329_quast_report.tsv
│   ├── SRR13643280_quast_report.tsv
│   ├── SRR14436834_quast_report.tsv
│   ├── SRR14634837_quast_report.tsv
│   ├── SRR7738178_quast_report.tsv
│   ├── SRR7889058_quast_report.tsv
│   ├── strep1_GCA_001412635.1_quast_report.tsv
│   ├── strep1_GCA_016724885.1_quast_report.tsv
│   ├── strep1_GCA_900475035.1_quast_report.tsv
│   ├── streppneumo_GCA_000221985.1_quast_report.tsv
│   ├── streppneumo_GCA_002076835.1_quast_report.tsv
│   ├── vibrio_GCA_002953375.1_quast_report.tsv
│   ├── vibrio_GCA_004355205.1_quast_report.tsv
│   ├── vibrio_GCA_009665315.1_quast_report.tsv
│   ├── vibrio_GCA_009665515.2_quast_report.tsv
│   └── vibrio_GCA_009763645.1_quast_report.tsv
├── seqsero2
│   ├── salm_GCA_001652385.2
│   │   ├── SeqSero_log.txt
│   │   ├── SeqSero_result.tsv
│   │   └── SeqSero_result.txt
│   ├── salm_GCA_013344545.1
│   │   ├── SeqSero_log.txt
│   │   ├── SeqSero_result.tsv
│   │   └── SeqSero_result.txt
│   ├── salm_GCA_019710395.3
│   │   ├── SeqSero_log.txt
│   │   ├── SeqSero_result.tsv
│   │   └── SeqSero_result.txt
│   ├── seqsero2_results.txt
│   └── SRR7889058
│       ├── SeqSero_log.txt
│       ├── SeqSero_result.tsv
│       ├── SeqSero_result.txt
│       └── SRR7889058_contigs.fa
├── seqsero2s
│   ├── salm_GCA_001652385.2
│   │   ├── data_log.txt
│   │   ├── salm_GCA_001652385.2.fasta
│   │   └── SeqSero_log.txt
│   ├── salm_GCA_013344545.1
│   │   ├── data_log.txt
│   │   ├── salm_GCA_013344545.1.fasta
│   │   └── SeqSero_log.txt
│   ├── salm_GCA_019710395.3
│   │   ├── data_log.txt
│   │   ├── salm_GCA_019710395.3.fasta
│   │   └── SeqSero_log.txt
│   ├── seqsero2s_results.txt
│   └── SRR7889058
│       ├── data_log.txt
│       ├── mlst.json
│       ├── SeqSero_log.txt
│       ├── SeqSero_result.tsv
│       ├── SeqSero_result.txt
│       └── SRR7889058_contigs.fa
├── serotypefinder
│   ├── ecoli_GCA_003019175.1
│   │   ├── data.json
│   │   ├── Hit_in_genome_seq.fsa
│   │   ├── results_tab.tsv
│   │   ├── results.txt
│   │   └── Serotype_allele_seq.fsa
│   ├── ecoli_GCA_009738455.1
│   │   ├── data.json
│   │   ├── Hit_in_genome_seq.fsa
│   │   ├── results_tab.tsv
│   │   ├── results.txt
│   │   └── Serotype_allele_seq.fsa
│   ├── ecoli_GCA_023823105.1
│   │   ├── data.json
│   │   ├── Hit_in_genome_seq.fsa
│   │   ├── results_tab.tsv
│   │   ├── results.txt
│   │   └── Serotype_allele_seq.fsa
│   ├── serotypefinder_results.txt
│   ├── SRR11725329
│   │   ├── data.json
│   │   ├── Hit_in_genome_seq.fsa
│   │   ├── results_tab.tsv
│   │   ├── results.txt
│   │   └── Serotype_allele_seq.fsa
│   └── SRR7738178
│       ├── data.json
│       ├── Hit_in_genome_seq.fsa
│       ├── results_tab.tsv
│       ├── results.txt
│       └── Serotype_allele_seq.fsa
├── shigapass
│   ├── ecoli_GCA_003019175.1
│   │   └── ShigaPass_summary.csv
│   ├── ecoli_GCA_009738455.1
│   │   └── ShigaPass_summary.csv
│   ├── ecoli_GCA_023823105.1
│   │   └── ShigaPass_summary.csv
│   ├── shigapass_summary.tsv
│   ├── SRR11725329
│   │   └── ShigaPass_summary.csv
│   └── SRR7738178
│       └── ShigaPass_summary.csv
├── skani
│   ├── 82300018-UT-M70330-230725_skani.tsv
│   ├── Acinetobacter_GCF_008632635.1_skani.tsv
│   ├── burkholderia_GCF_009586235.1_skani.tsv
│   ├── cronobacter_GCF_001277215.2_skani.tsv
│   ├── ecoli_GCA_003019175.1_skani.tsv
│   ├── ecoli_GCA_009738455.1_skani.tsv
│   ├── ecoli_GCA_023823105.1_skani.tsv
│   ├── kleb_GCF_000240185.1_skani.tsv
│   ├── kleb_GCF_003812925.1_skani.tsv
│   ├── kleb_GCF_015139575.1_skani.tsv
│   ├── legionella_GCA_001753085.1_skani.tsv
│   ├── myco_GCF_000195955.2_skani.tsv
│   ├── Neisseria_GCA_022869645.1_skani.tsv
│   ├── Neisseria_GCF_005221285.1_skani.tsv
│   ├── Neisseria_GCF_005221305.1_skani.tsv
│   ├── ralstonia_GCF_021173085.1_skani.tsv
│   ├── salm_GCA_001652385.2_skani.tsv
│   ├── salm_GCA_013344545.1_skani.tsv
│   ├── salm_GCA_019710395.3_skani.tsv
│   ├── shinella_GCF_020883495.1_skani.tsv
│   ├── skani_summary.tsv
│   ├── SRR11725329_skani.tsv
│   ├── SRR13643280_skani.tsv
│   ├── SRR14436834_skani.tsv
│   ├── SRR14634837_skani.tsv
│   ├── SRR7738178_skani.tsv
│   ├── SRR7889058_skani.tsv
│   ├── strep1_GCA_001412635.1_skani.tsv
│   ├── strep1_GCA_016724885.1_skani.tsv
│   ├── strep1_GCA_900475035.1_skani.tsv
│   ├── streppneumo_GCA_000221985.1_skani.tsv
│   ├── streppneumo_GCA_002076835.1_skani.tsv
│   ├── vibrio_GCA_002953375.1_skani.tsv
│   ├── vibrio_GCA_004355205.1_skani.tsv
│   ├── vibrio_GCA_009665315.1_skani.tsv
│   ├── vibrio_GCA_009665515.2_skani.tsv
│   └── vibrio_GCA_009763645.1_skani.tsv
├── spades
│   ├── 82300018-UT-M70330-230725
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   ├── spades.log
│   │   └── warnings.log
│   ├── SRR11725329
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   └── spades.log
│   ├── SRR13643280
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   └── spades.log
│   ├── SRR14436834
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   ├── spades.log
│   │   └── warnings.log
│   ├── SRR14634837
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   └── spades.log
│   ├── SRR7738178
│   │   ├── assembly_graph_after_simplification.gfa
│   │   ├── assembly_graph.fastg
│   │   ├── assembly_graph_with_scaffolds.gfa
│   │   ├── before_rr.fasta
│   │   ├── contigs.fasta
│   │   ├── contigs.paths
│   │   ├── dataset.info
│   │   ├── input_dataset.yaml
│   │   ├── misc
│   │   │   └── broken_scaffolds.fasta
│   │   ├── params.txt
│   │   ├── run_spades.sh
│   │   ├── run_spades.yaml
│   │   ├── scaffolds.fasta
│   │   ├── scaffolds.paths
│   │   └── spades.log
│   └── SRR7889058
│       ├── assembly_graph_after_simplification.gfa
│       ├── assembly_graph.fastg
│       ├── assembly_graph_with_scaffolds.gfa
│       ├── before_rr.fasta
│       ├── contigs.fasta
│       ├── contigs.paths
│       ├── dataset.info
│       ├── input_dataset.yaml
│       ├── misc
│       │   └── broken_scaffolds.fasta
│       ├── params.txt
│       ├── run_spades.sh
│       ├── run_spades.yaml
│       ├── scaffolds.fasta
│       ├── scaffolds.paths
│       ├── spades.log
│       └── warnings.log
├── summary
│   ├── grandeur_extended_summary.tsv
│   ├── grandeur_extended_summary.txt
│   ├── software_versions_mqc.yml
│   ├── software_versions.yml
│   └── sylph_download_summary.tsv
└── sylph
    ├── 82300018-UT-M70330-230725_sylph.tsv
    ├── Acinetobacter_GCF_008632635.1_sylph.tsv
    ├── burkholderia_GCF_009586235.1_sylph.tsv
    ├── cronobacter_GCF_001277215.2_sylph.tsv
    ├── ecoli_GCA_003019175.1_sylph.tsv
    ├── ecoli_GCA_009738455.1_sylph.tsv
    ├── ecoli_GCA_023823105.1_sylph.tsv
    ├── kleb_GCF_000240185.1_sylph.tsv
    ├── kleb_GCF_003812925.1_sylph.tsv
    ├── kleb_GCF_015139575.1_sylph.tsv
    ├── legionella_GCA_001753085.1_sylph.tsv
    ├── myco_GCF_000195955.2_sylph.tsv
    ├── Neisseria_GCA_022869645.1_sylph.tsv
    ├── Neisseria_GCF_005221285.1_sylph.tsv
    ├── Neisseria_GCF_005221305.1_sylph.tsv
    ├── ralstonia_GCF_021173085.1_sylph.tsv
    ├── salm_GCA_001652385.2_sylph.tsv
    ├── salm_GCA_013344545.1_sylph.tsv
    ├── salm_GCA_019710395.3_sylph.tsv
    ├── shinella_GCF_020883495.1_sylph.tsv
    ├── SRR11725329_sylph.tsv
    ├── SRR13643280_sylph.tsv
    ├── SRR14436834_sylph.tsv
    ├── SRR14634837_sylph.tsv
    ├── SRR7738178_sylph.tsv
    ├── SRR7889058_sylph.tsv
    ├── strep1_GCA_001412635.1_sylph.tsv
    ├── strep1_GCA_016724885.1_sylph.tsv
    ├── strep1_GCA_900475035.1_sylph.tsv
    ├── streppneumo_GCA_000221985.1_sylph.tsv
    ├── streppneumo_GCA_002076835.1_sylph.tsv
    ├── sylph_summary.tsv
    ├── vibrio_GCA_002953375.1_sylph.tsv
    ├── vibrio_GCA_004355205.1_sylph.tsv
    ├── vibrio_GCA_009665315.1_sylph.tsv
    ├── vibrio_GCA_009665515.2_sylph.tsv
    └── vibrio_GCA_009763645.1_sylph.tsv
             
```

Example results files for each analysis and why they matter are in a different subsection of the wiki labelled [processes]().