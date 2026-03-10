# SHIGAPASS

About: |
> ShigaPass is a new in silico tool used to predict Shigella serotypes and to differentiate between Shigella, EIEC (Enteroinvasive E. coli), and non Shigella/EIEC using assembled whole genomes.

- https://github.com/imanyass/ShigaPass

Documentation : https://github.com/imanyass/ShigaPass

Citation : https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000961

Directory tree:
```
shigapass/
├── shigapass_summary.tsv
└── sample
    └── ShigaPass_summary.csv
```

Example file for an individual sample (ShigaPass_summary.csv)

```
Name;rfb;rfb_hits,(%);MLST;fliC;CRISPR;ipaH;Predicted_Serotype;Predicted_FlexSerotype;Comments
SRR11725329_contigs;ND;ND,(0.0%);ND;ND;ND;ipaH-;Not Shigella/EIEC;;
```


Example file for a run (shigapass_summary.tsv)
```
sample	Name	rfb	rfb_hits,(%)	MLST	fliC	CRISPR	ipaH	Predicted_Serotype	Predicted_FlexSerotype	Comments
SRR11725329	SRR11725329_contigs	ND	ND,(0.0%)	ND	ND	ND	ipaH-	Not Shigella/EIEC		
SRR7738178	SRR7738178_contigs	D	39,(13.6%)	ST152	ShH24(ShH1cplx)	A-var0,27,7,10	ipaH+	SS		
ecoli_GCA_003019175.1	ecoli_GCA_003019175	ND	ND,(0.0%)	ND	ND	ND	ipaH-	Not Shigella/EIEC		
ecoli_GCA_009738455.1	ecoli_GCA_009738455	ND	ND,(0.0%)	ND	ND	ND	ipaH-	Not Shigella/EIEC		
ecoli_GCA_023823105.1	ecoli_GCA_023823105	ND	ND,(0.0%)	ND	ND	ND	ipaH-	Not Shigella/EIEC
```