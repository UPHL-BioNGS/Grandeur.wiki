# SerotypeFinder

About: |
> In silico typing of _Neisseria meningitidis_ contigs

Documentation : https://github.com/MDU-PHL/meningotype

Citation : 

Directory tree:
```
meningotype/
├── meningotype_summary.tsv
└── sample.tsv
```

Example file for an individual sample (sample.tsv)

```
SAMPLE_ID	SEROGROUP	ctrA	MLST	PorA	FetA	PorB	fHbp	NHBA	NadA	BAST
Neisseria_GCA_022869645.1.fasta	A	ctrA	-	5-2,10	F1-5	-	-	-	-	-
```


Example file for a run (meningotype_summary.tsv)
```
sample	SAMPLE_ID	SEROGROUP	ctrA	MLST	PorA	FetA	PorB	fHbp	NHBA	NadA	BAST
Neisseria_GCA_022869645.1	Neisseria_GCA_022869645.1.fasta	A	ctrA	-	5-2,10	F1-5	-	-	-	-	-
```