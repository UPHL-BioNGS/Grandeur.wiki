# SEQSERO2S

About: |
> Salmonella serotype prediction from genome sequencing data.

Documentation : https://github.com/denglab/SeqSero2s

Citation : https://journals.asm.org/doi/10.1128/aem.01746-19

Directory tree:
```
seqsero2s/
├── seqsero2s_results.txt
└── sample
    ├── data_log.txt
    ├── mlst.json
    ├── SeqSero_log.txt
    ├── SeqSero_result.tsv
    ├── SeqSero_result.txt
    └── sample_contigs.fa
```

Example file for an individual sample (SeqSero_result.tsv)

```
Sample name	Output directory	Input files	O antigen prediction	H1 antigen prediction(fliC)	H2 antigen prediction(fljB)	Predicted identification	Predicted antigenic profile	Predicted serotype	Predicted serotype (SeqSero2 v1.3.2)	Note	ST
SRR7889058	/Volumes/NGS_2/Bioinformatics/eriny/testing_grandeur/2026-03-10/work/68/e107c6d127743dcf784c3190f252bf/seqsero2s/SRR7889058	SRR7889058_contigs.fa	8	e,h	1,2	Salmonella enterica subspecies enterica (subspecies I)	8:e,h:1,2	Newport	Newport		132
```

Example file for an individual sample (SeqSero_result.txt)
```
Sample name:	SRR7889058
Output directory:	/Volumes/NGS_2/Bioinformatics/eriny/testing_grandeur/2026-03-10/work/68/e107c6d127743dcf784c3190f252bf/seqsero2s/SRR7889058
Input files:	SRR7889058_contigs.fa
O antigen prediction:	8
H1 antigen prediction(fliC):	e,h
H2 antigen prediction(fljB):	1,2
Predicted identification:	Salmonella enterica subspecies enterica (subspecies I)
Predicted antigenic profile:	8:e,h:1,2
Predicted serotype:	Newport
Predicted serotype (SeqSero2 v1.3.2):	Newport
Note:	
Sequence type:	132
Number of ST132 strains in EnteroBase:	989
aroC:	2
dnaN:	57
hemD:	15
hisD:	14
purE:	15
sucA:	20
thrA:	12
```



Example file for a run (seqsero2s_results.txt)
```
sample	Output directory	Input files	O antigen prediction	H1 antigen prediction(fliC)	H2 antigen prediction(fljB)	Predicted identification	Predicted antigenic profile	Predicted serotype	Predicted serotype (SeqSero2 v1.3.2)	Note	ST
SRR7889058	/Volumes/NGS_2/Bioinformatics/eriny/testing_grandeur/2026-03-10/work/68/e107c6d127743dcf784c3190f252bf/seqsero2s/SRR7889058	SRR7889058_contigs.fa	8	e,h	1,2	Salmonella enterica subspecies enterica (subspecies I)	8:e,h:1,2	Newport	Newport		132
```