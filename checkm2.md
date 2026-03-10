# CHECKM2

About: |
> CheckM2 uses two distinct machine learning models to predict genome completeness. The 'general' gradient boost model is able to generalize well and is intended to be used on organisms not well represented in GenBank or RefSeq (roughly, when an organism is novel at the level of order, class or phylum). The 'specific' neural network model is more accurate when predicting completeness of organisms more closely related to the reference training set (roughly, when an organism belongs to a known species, genus or family). CheckM2 uses a cosine similarity calculation to automatically determine the appropriate completeness model for each input genome, but you can also force the use of a particular completeness model, or get the prediction outputs for both. There is only one contamination model (based on gradient boost) which is applied regardless of taxonomic novelty and works well across all cases.

- https://github.com/chklovski/CheckM2

Documentation : https://github.com/chklovski/CheckM2

Citation : https://pubmed.ncbi.nlm.nih.gov/37500759/

Directory tree:
```
checkm2/
└── checkm2_summary.tsv 
```

Example file for an individual sample (checkm2/sample/quality_report.tsv)
```
Name	Completeness	Contamination	Completeness_Model_Used	Translation_Table_Used	Coding_Density	Contig_N50	Average_Gene_Length	Genome_Size	GC_Content	Total_Coding_Sequences	Total_Contigs	Max_Contig_Length	Additional_Notes
SRR7738178_contigs	100.0	0.04	Neural Network (Specific Model)	11	0.866	25896	267.1983455175067	4803788	0.51	5198	759	88339	None

```

Example file for a run (checkm2_summary.tsv)
```
Name	Completeness	Contamination	Completeness_Model_Used	Translation_Table_Used	Coding_Density	Contig_N50	Average_Gene_Length	Genome_Size	GC_Content	Total_Coding_Sequences	Total_Contigs	Max_Contig_Length	Additional_Notes
82300018-UT-M70330-230725_contigs	100.0	0.18	Neural Network (Specific Model)	11	0.822	31336	246.54247624450436331016	0.35	7051	773	162525	None
SRR11725329_contigs	100.0	0.88	Neural Network (Specific Model)	11	0.88	334258	302.00913330742327	5287107	0.51	5146	188	621069	None
SRR13643280_contigs	100.0	0.22	Neural Network (Specific Model)	11	0.878	94742	307.0563455862624	3908458	0.39	3727	161	234757	None
SRR14436834_contigs	100.0	0.25	Neural Network (Specific Model)	11	0.888	17852	319.56598577002524	4697255	0.67	4357	489	126274	None
SRR14634837_contigs	100.0	0.66	Neural Network (Specific Model)	11	0.877	294187	305.45753424657534	5709554	0.57	5475	160	712991	None
SRR7738178_contigs	100.0	0.04	Neural Network (Specific Model)	11	0.866	25896	267.1983455175067	4803788	0.51	5198	759	88339	None
SRR7889058_contigs	100.0	0.05	Neural Network (Specific Model)	11	0.875	525710	310.36071428571427	4757126	0.52	4480	101	1242649	None
```