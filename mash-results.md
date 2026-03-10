#  mash

About: |
> Fast genome and metagenome distance estimation using MinHash


While both tools rely on creating rapid, lightweight "sketches" of sequencing data, they answer two fundamentally different questions about your sample.
- `mash dist` (Measuring Similarity): Calculates the overall mutation distance between a sequence and known reference genomes. In the results, a distance score close to zero (often $D < 0.05$ for the same species) indicates closely related genomes.
- `mash screen` (Measuring Containment): We use this to determine how much of a specific reference genome is hidden within a larger, mixed pool of data (like raw sequencing reads). Detect specific pathogens, flag unexpected contaminants, or estimate the composition of a mixed sample directly from raw reads without the need for prior assembly.


Documentation : https://mash.readthedocs.io/en/latest/

Citation : https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0997-x

Directory tree:
```
mash
├── mashdist_summary.csv
├── mash_err_summary.csv
├── mashscreen_summary.txt
├── sample.mashdist.txt
└── sample.mashscreen.txt
```
Example file for an individual sample (sample.mashscreen.txt)
```
1	1000/1000	1	0	Klebsiella_pneumoniae_GCF_000240185.1.fasta	[7 seqs] NC_016845.1 Klebsiella pneumoniae subsp. pneumoniae HS11286 chromosome, complete genome [...]
```

Example file for an individual sample (sample.mashdist.txt)
```
Klebsiella_pneumoniae_GCF_000240185.1.fasta	NC_016845.1	0	0	1000/1000
Klebsiella_africana_GCF_020526085.1.fasta	NC_016845.1	0.0482105	0	222/1000
Klebsiella_variicola_GCF_020525545.1.fasta	NC_016845.1	0.0505746	0	209/1000
Klebsiella_quasivariicola_GCF_020525665.1.fasta	NC_016845.1	0.0563082	0	181/1000
Klebsiella_quasipneumoniae_GCF_020099175.1.fasta	NC_016845.1	0.0608169	0	162/1000
```

Example file for a run (mashscreen_summary.txt)
```
sample,identity,shared-hashes,median-multiplicity,p-value,query-ID,organism
82300018-UT-M70330-230725,0.983092,699/1000,13,0,Bacillus_cereus_GCF_006094295.1.fasta,Bacillus_cereus
Acinetobacter_GCF_008632635.1,0.979118,642/1000,1,0,Acinetobacter_baumannii_GCF_009035845.1.fasta,Acinetobacter_baumannii
Neisseria_GCA_022869645.1,1,1000/1000,1,0,Neisseria_meningitidis_GCF_022869645.1.fasta,Neisseria_meningitidis
Neisseria_GCF_005221285.1,1,1000/1000,1,0,Neisseria_flavescens_GCF_005221285.1.fasta,Neisseria_flavescens
Neisseria_GCF_005221305.1,1,1000/1000,1,0,Neisseria_subflava_GCF_005221305.1.fasta,Neisseria_subflava
SRR11725329,0.97285,561/1000,21,0,Escherichia_coli_GCF_000005845.2.fasta,Escherichia_coli
SRR13643280,0.980195,657/1000,28,0,Acinetobacter_baumannii_GCF_009035845.1.fasta,Acinetobacter_baumannii
SRR14436834,0.990537,819/1000,7,0,Stenotrophomonas_muris_GCF_052751275.1.fasta,Stenotrophomonas_muris
SRR14634837,0.989489,801/1000,21,0,Klebsiella_pneumoniae_GCF_000240185.1.fasta,Klebsiella_pneumoniae
SRR7738178,0.99957,991/1000,18,0,Shigella_sonnei_GCF_002950395.1.fasta,Shigella_sonnei
SRR7889058,0.988897,791/1000,20,0,Salmonella_enterica_GCF_000006945.2.fasta,Salmonella_enterica
burkholderia_GCF_009586235.1,1,1000/1000,1,0,Burkholderia_cepacia_GCF_009586235.1.fasta,Burkholderia_cepacia
cronobacter_GCF_001277215.2,1,1000/1000,1,0,Cronobacter_malonaticus_GCF_001277215.2.fasta,Cronobacter_malonaticus
ecoli_GCA_003019175.1,0.900615,111/1000,1,0,Escherichia_coli_GCF_000005845.2.fasta,Escherichia_coli
ecoli_GCA_003019175.1,0.988419,783/1000,1,0,Shigella_boydii_GCF_002290485.1.fasta,Shigella_boydii
ecoli_GCA_009738455.1,0.998008,959/1000,1,0,Escherichia_coli_GCF_000008865.2.fasta,Escherichia_coli
ecoli_GCA_023823105.1,0.977117,615/1000,1,0,Escherichia_coli_GCF_000005845.2.fasta,Escherichia_coli
ecoli_GCA_023823105.1,0.901759,114/1000,1,0,Shigella_dysenteriae_GCF_022354085.1.fasta,Shigella_dysenteriae
kleb_GCF_000240185.1,1,1000/1000,1,0,Klebsiella_pneumoniae_GCF_000240185.1.fasta,Klebsiella_pneumoniae
kleb_GCF_003812925.1,0.994731,895/1000,1,0,Klebsiella_oxytoca_GCF_900636985.1.fasta,Klebsiella_oxytoca
kleb_GCF_015139575.1,1,1000/1000,1,0,Klebsiella_michiganensis_GCF_015139575.1.fasta,Klebsiella_michiganensis
legionella_GCA_001753085.1,0.99776,954/1000,1,0,Legionella_pneumophila_GCF_001941585.1.fasta,Legionella_pneumophila
myco_GCF_000195955.2,1,1000/1000,1,0,Mycobacterium_tuberculosis_GCF_000195955.2.fasta,Mycobacterium_tuberculosis
ralstonia_GCF_021173085.1,1,1000/1000,1,0,Ralstonia_wenshanensis_GCF_021173085.2.fasta,Ralstonia_wenshanensis
salm_GCA_001652385.2,0.995415,908/1000,1,0,Salmonella_enterica_GCF_000006945.2.fasta,Salmonella_enterica
salm_GCA_013344545.1,0.985573,737/1000,1,0,Salmonella_enterica_GCF_000006945.2.fasta,Salmonella_enterica
salm_GCA_019710395.3,0.997007,939/1000,1,0,Salmonella_enterica_GCF_000006945.2.fasta,Salmonella_enterica
shinella_GCF_020883495.1,1,1000/1000,1,0,Shinella_zoogloeoides_GCF_020883495.1.fasta,Shinella_zoogloeoides
strep1_GCA_001412635.1,0.909686,137/1000,1,0,Streptococcus_anginosus_GCF_900636475.1.fasta,Streptococcus_anginosus
strep1_GCA_001412635.1,0.968625,512/1000,1,0,Streptococcus_periodonticum_GCF_003963555.1.fasta,Streptococcus_periodonticum
strep1_GCA_016724885.1,0.964293,466/1000,1,0,Streptococcus_dysgalactiae_GCF_016128095.1.fasta,Streptococcus_dysgalactiae
strep1_GCA_900475035.1,1,1000/1000,1,0,Streptococcus_pyogenes_GCF_900475035.1.fasta,Streptococcus_pyogenes
streppneumo_GCA_000221985.1,1,1000/1000,1,0,Streptococcus_pseudopneumoniae_GCF_000221985.1.fasta,Streptococcus_pseudopneumoniae
streppneumo_GCA_002076835.1,0.987263,764/1000,1,0,Streptococcus_pneumoniae_GCF_001457635.1.fasta,Streptococcus_pneumoniae
vibrio_GCA_002953375.1,0.974314,579/1000,1,0,Vibrio_fluvialis_GCF_001558415.2.fasta,Vibrio_fluvialis
vibrio_GCA_004355205.1,0.912446,146/1000,1,0,Vibrio_floridensis_GCF_021852965.1.fasta,Vibrio_floridensis
vibrio_GCA_004355205.1,0.962178,445/1000,1,0,Vibrio_vulnificus_GCF_002224265.1.fasta,Vibrio_vulnificus
vibrio_GCA_009665315.1,0.984803,725/1000,1,0,Vibrio_harveyi_GCF_030060435.1.fasta,Vibrio_harveyi
vibrio_GCA_009665515.2,0.982282,687/1000,1,0,Vibrio_cholerae_GCF_008369605.1.fasta,Vibrio_cholerae
vibrio_GCA_009763645.1,0.98608,745/1000,1,0,Vibrio_parahaemolyticus_GCF_000196095.1.fasta,Vibrio_parahaemolyticus
```

Example file for a run (mashdist_summary.csv)
```
sample,reference,query,mash-distance,P-value,matching-hashes,organism
82300018-UT-M70330-230725,Bacillus_cereus_GCF_006094295.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0233762,0,441/1000,Bacillus_cereus
82300018-UT-M70330-230725,Bacillus_bombysepticus_GCF_037144555.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0364545,0,303/1000,Bacillus_bombysepticus
82300018-UT-M70330-230725,Bacillus_thuringiensis_GCF_000161615.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0397669,0,277/1000,Bacillus_thuringiensis
82300018-UT-M70330-230725,Bacillus_tropicus_GCF_031357045.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0716227,0,125/1000,Bacillus_tropicus
82300018-UT-M70330-230725,Bacillus_shihchuchen_GCF_046575425.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0726524,0,122/1000,Bacillus_shihchuchen
82300018-UT-M70330-230725,Bacillus_dicomae_GCF_006494425.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0751681,0,115/1000,Bacillus_dicomae
82300018-UT-M70330-230725,Bacillus_sanguinis_GCF_018332475.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0755413,0,114/1000,Bacillus_sanguinis
82300018-UT-M70330-230725,Bacillus_wiedmannii_GCF_008807735.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0759181,0,113/1000,Bacillus_wiedmannii
82300018-UT-M70330-230725,Bacillus_anthracis_GCF_000008445.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0762985,0,112/1000,Bacillus_anthracis
82300018-UT-M70330-230725,Bacillus_pacificus_GCF_020861345.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0770708,0,110/1000,Bacillus_pacificus
82300018-UT-M70330-230725,Bacillus_fungorum_GCF_002746455.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0778587,0,108/1000,Bacillus_fungorum
82300018-UT-M70330-230725,Bacillus_pretiosus_GCF_052947655.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0778587,0,108/1000,Bacillus_pretiosus
82300018-UT-M70330-230725,Bacillus_paramobilis_GCF_038096195.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0790711,0,105/1000,Bacillus_paramobilis
82300018-UT-M70330-230725,Bacillus_toyonensis_GCF_016605985.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0794837,0,104/1000,Bacillus_toyonensis
82300018-UT-M70330-230725,Bacillus_albus_GCF_030292135.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.080322,0,102/1000,Bacillus_albus
82300018-UT-M70330-230725,Bacillus_mobilis_GCF_001884045.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0807479,0,101/1000,Bacillus_mobilis
82300018-UT-M70330-230725,Bacillus_basilensis_GCF_050630465.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0811785,0,100/1000,Bacillus_basilensis
82300018-UT-M70330-230725,Bacillus_luti_GCF_009739945.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0811785,0,100/1000,Bacillus_luti
82300018-UT-M70330-230725,Bacillus_paranthracis_GCF_024296885.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0820539,0,98/1000,Bacillus_paranthracis
82300018-UT-M70330-230725,Bacillus_nitratireducens_GCF_036320425.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0926182,0,77/1000,Bacillus_nitratireducens
82300018-UT-M70330-230725,Bacillus_hominis_GCF_030348325.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0937829,0,75/1000,Bacillus_hominis
82300018-UT-M70330-230725,Bacillus_mycoides_GCF_018739485.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0943778,0,74/1000,Bacillus_mycoides
82300018-UT-M70330-230725,Bacillus_proteolyticus_GCF_001884065.1.fasta,M70330:346:000000000-L6T78:1:1101:14724:1942,0.0962153,0,71/1000,Bacillus_proteolyticus
Acinetobacter_GCF_008632635.1,Acinetobacter_baumannii_GCF_009035845.1.fasta,NZ_CP043953.1,0.0205456,0,481/1000,Acinetobacter_baumannii
Acinetobacter_GCF_008632635.1,Acinetobacter_nosocomialis_GCF_041021905.1.fasta,NZ_CP043953.1,0.0744324,0,117/1000,Acinetobacter_nosocomialis
Acinetobacter_GCF_008632635.1,Acinetobacter_seifertii_GCF_016064815.1.fasta,NZ_CP043953.1,0.0843302,0,93/1000,Acinetobacter_seifertii
Acinetobacter_GCF_008632635.1,Acinetobacter_pittii_GCF_000191145.1.fasta,NZ_CP043953.1,0.0949813,0,73/1000,Acinetobacter_pittii
Neisseria_GCA_022869645.1,Neisseria_meningitidis_GCF_022869645.1.fasta,CP064367.1,0,0,1000/1000,Neisseria_meningitidis
Neisseria_GCA_022869645.1,Neisseria_gonorrhoeae_GCF_013030075.1.fasta,CP064367.1,0.0393656,0,280/1000,Neisseria_gonorrhoeae
Neisseria_GCA_022869645.1,Neisseria_viridiae_GCF_962747945.1.fasta,CP064367.1,0.0468354,0,230/1000,Neisseria_viridiae
Neisseria_GCA_022869645.1,Neisseria_uirgultaei_GCF_962719845.1.fasta,CP064367.1,0.0473443,0,227/1000,Neisseria_uirgultaei
Neisseria_GCA_022869645.1,Neisseria_benedictiae_GCF_958267435.1.fasta,CP064367.1,0.0494626,0,215/1000,Neisseria_benedictiae
Neisseria_GCA_022869645.1,Neisseria_polysaccharea_GCF_963392925.1.fasta,CP064367.1,0.0494626,0,215/1000,Neisseria_polysaccharea
Neisseria_GCA_022869645.1,Neisseria_blantyrii_GCF_962747855.1.fasta,CP064367.1,0.0498292,0,213/1000,Neisseria_blantyrii
Neisseria_GCA_022869645.1,Neisseria_bergeri_GCF_962704615.1.fasta,CP064367.1,0.0509537,0,207/1000,Neisseria_bergeri
Neisseria_GCA_022869645.1,Neisseria_basseii_GCF_962707005.1.fasta,CP064367.1,0.0535266,0,194/1000,Neisseria_basseii
Neisseria_GCA_022869645.1,Neisseria_maigaei_GCF_958267405.1.fasta,CP064367.1,0.0549966,0,187/1000,Neisseria_maigaei
Neisseria_GCA_022869645.1,Neisseria_lactamica_GCF_003351565.1.fasta,CP064367.1,0.0560862,0,182/1000,Neisseria_lactamica
Neisseria_GCA_022869645.1,Neisseria_cinerea_GCF_900475315.1.fasta,CP064367.1,0.0816138,0,99/1000,Neisseria_cinerea
Neisseria_GCF_005221285.1,Neisseria_flavescens_GCF_005221285.1.fasta,NZ_CP039886.1,0,0,1000/1000,Neisseria_flavescens
Neisseria_GCF_005221285.1,Neisseria_subflava_GCF_005221305.1.fasta,NZ_CP039886.1,0.0442483,0,246/1000,Neisseria_subflava
Neisseria_GCF_005221285.1,Neisseria_perflava_GCF_041433205.1.fasta,NZ_CP039886.1,0.0491,0,217/1000,Neisseria_perflava
Neisseria_GCF_005221305.1,Neisseria_subflava_GCF_005221305.1.fasta,NZ_CP039887.1,0,0,1000/1000,Neisseria_subflava
Neisseria_GCF_005221305.1,Neisseria_flavescens_GCF_005221285.1.fasta,NZ_CP039887.1,0.0442483,0,246/1000,Neisseria_flavescens
Neisseria_GCF_005221305.1,Neisseria_perflava_GCF_041433205.1.fasta,NZ_CP039887.1,0.0455159,0,238/1000,Neisseria_perflava
SRR11725329,Escherichia_coli_GCF_000005845.2.fasta,SRR11725329.1,0.0342477,0,322/1000,Escherichia_coli
SRR11725329,Shigella_sonnei_GCF_002950395.1.fasta,SRR11725329.1,0.0365754,0,302/1000,Shigella_sonnei
SRR11725329,Shigella_boydii_GCF_002290485.1.fasta,SRR11725329.1,0.0374354,0,295/1000,Shigella_boydii
SRR11725329,Escherichia_coli_GCF_000008865.2.fasta,SRR11725329.1,0.0375603,0,294/1000,Escherichia_coli
SRR11725329,Shigella_dysenteriae_GCF_022354085.1.fasta,SRR11725329.1,0.0380652,0,290/1000,Shigella_dysenteriae
SRR11725329,Shigella_flexneri_GCF_000006925.2.fasta,SRR11725329.1,0.0384495,0,287/1000,Shigella_flexneri
SRR11725329,Escherichia_ruysiae_GCF_902498915.1.fasta,SRR11725329.1,0.0674584,0,138/1000,Escherichia_ruysiae
SRR11725329,Escherichia_whittamii_GCF_014836715.1.fasta,SRR11725329.1,0.0774628,0,109/1000,Escherichia_whittamii
SRR11725329,Escherichia_fergusonii_GCF_020097475.1.fasta,SRR11725329.1,0.0799006,0,103/1000,Escherichia_fergusonii
SRR11725329,Escherichia_marmotae_GCF_029962465.1.fasta,SRR11725329.1,0.0872439,0,87/1000,Escherichia_marmotae
SRR11725329,Escherichia_albertii_GCF_028622335.1.fasta,SRR11725329.1,0.0898429,0,82/1000,Escherichia_albertii
SRR13643280,Acinetobacter_baumannii_GCF_009035845.1.fasta,SRR13643280.1,0.0217093,0,464/1000,Acinetobacter_baumannii
SRR13643280,Acinetobacter_nosocomialis_GCF_041021905.1.fasta,SRR13643280.1,0.0755413,0,114/1000,Acinetobacter_nosocomialis
SRR13643280,Acinetobacter_seifertii_GCF_016064815.1.fasta,SRR13643280.1,0.0862491,0,89/1000,Acinetobacter_seifertii
SRR13643280,Acinetobacter_chenhuanii_GCF_041021895.1.fasta,SRR13643280.1,0.0962153,0,71/1000,Acinetobacter_chenhuanii
SRR13643280,Acinetobacter_pittii_GCF_000191145.1.fasta,SRR13643280.1,0.0962153,0,71/1000,Acinetobacter_pittii
SRR13643280,Acinetobacter_geminorum_GCF_013009345.1.fasta,SRR13643280.1,0.0974869,0,69/1000,Acinetobacter_geminorum
SRR14436834,Stenotrophomonas_muris_GCF_052751275.1.fasta,SRR14436834.1,0.011621,0,644/1000,Stenotrophomonas_muris
SRR14436834,Stenotrophomonas_sepilia_GCF_977007095.1.fasta,SRR14436834.1,0.0574401,0,176/1000,Stenotrophomonas_sepilia
SRR14436834,Stenotrophomonas_pavanii_GCF_052605565.1.fasta,SRR14436834.1,0.0583726,0,172/1000,Stenotrophomonas_pavanii
SRR14436834,Stenotrophomonas_maltophilia_GCF_020641395.2.fasta,SRR14436834.1,0.0645437,0,148/1000,Stenotrophomonas_maltophilia
SRR14436834,Stenotrophomonas_thermophila_GCF_001499715.1.fasta,SRR14436834.1,0.0665597,0,141/1000,Stenotrophomonas_thermophila
SRR14436834,Stenotrophomonas_geniculata_GCF_034508895.1.fasta,SRR14436834.1,0.0690061,0,133/1000,Stenotrophomonas_geniculata
SRR14436834,Stenotrophomonas_hibiscicola_GCF_000382065.1.fasta,SRR14436834.1,0.0690061,0,133/1000,Stenotrophomonas_hibiscicola
SRR14436834,Stenotrophomonas_africana_GCF_013004645.1.fasta,SRR14436834.1,0.0696435,0,131/1000,Stenotrophomonas_africana
SRR14436834,Stenotrophomonas_riyadhensis_GCF_040256885.1.fasta,SRR14436834.1,0.0706202,0,128/1000,Stenotrophomonas_riyadhensis
SRR14436834,Stenotrophomonas_beteli_GCF_001431665.1.fasta,SRR14436834.1,0.0709514,0,127/1000,Stenotrophomonas_beteli
SRR14436834,Stenotrophomonas_forensis_GCF_028752115.1.fasta,SRR14436834.1,0.0816138,0,99/1000,Stenotrophomonas_forensis
SRR14436834,Stenotrophomonas_tuberculopleuritidis_GCF_030549525.1.fasta,SRR14436834.1,0.0962153,0,71/1000,Stenotrophomonas_tuberculopleuritidis
SRR14436834,Stenotrophomonas_indicatrix_GCF_004551575.1.fasta,SRR14436834.1,0.0974869,0,69/1000,Stenotrophomonas_indicatrix
SRR14634837,Klebsiella_pneumoniae_GCF_000240185.1.fasta,SRR14634837.1,0.0132573,0,609/1000,Klebsiella_pneumoniae
SRR14634837,Klebsiella_africana_GCF_020526085.1.fasta,SRR14634837.1,0.052714,0,198/1000,Klebsiella_africana
SRR14634837,Klebsiella_variicola_GCF_020525545.1.fasta,SRR14634837.1,0.0560862,0,182/1000,Klebsiella_variicola
SRR14634837,Klebsiella_quasivariicola_GCF_020525665.1.fasta,SRR14634837.1,0.0586096,0,171/1000,Klebsiella_quasivariicola
SRR14634837,Klebsiella_quasipneumoniae_GCF_020099175.1.fasta,SRR14634837.1,0.0628995,0,154/1000,Klebsiella_quasipneumoniae
SRR7738178,Shigella_sonnei_GCF_002950395.1.fasta,SRR7738178.1,0.00411762,0,847/1000,Shigella_sonnei
SRR7738178,Shigella_boydii_GCF_002290485.1.fasta,SRR7738178.1,0.0208145,0,477/1000,Shigella_boydii
SRR7738178,Escherichia_coli_GCF_000005845.2.fasta,SRR7738178.1,0.0219913,0,460/1000,Escherichia_coli
SRR7738178,Shigella_flexneri_GCF_000006925.2.fasta,SRR7738178.1,0.0219913,0,460/1000,Shigella_flexneri
SRR7738178,Shigella_dysenteriae_GCF_022354085.1.fasta,SRR7738178.1,0.0269047,0,397/1000,Shigella_dysenteriae
SRR7738178,Escherichia_coli_GCF_000008865.2.fasta,SRR7738178.1,0.0286795,0,377/1000,Escherichia_coli
SRR7738178,Escherichia_ruysiae_GCF_902498915.1.fasta,SRR7738178.1,0.0683793,0,135/1000,Escherichia_ruysiae
SRR7738178,Escherichia_whittamii_GCF_014836715.1.fasta,SRR7738178.1,0.0762985,0,112/1000,Escherichia_whittamii
SRR7738178,Escherichia_fergusonii_GCF_020097475.1.fasta,SRR7738178.1,0.0786628,0,106/1000,Escherichia_fergusonii
SRR7738178,Escherichia_albertii_GCF_028622335.1.fasta,SRR7738178.1,0.0857608,0,90/1000,Escherichia_albertii
SRR7738178,Escherichia_marmotae_GCF_029962465.1.fasta,SRR7738178.1,0.0949813,0,73/1000,Escherichia_marmotae
SRR7889058,Salmonella_enterica_GCF_000006945.2.fasta,SRR7889058.1,0.0132573,0,609/1000,Salmonella_enterica
SRR7889058,Salmonella_bongori_GCF_000252995.1.fasta,SRR7889058.1,0.0962153,0,71/1000,Salmonella_bongori
burkholderia_GCF_009586235.1,Burkholderia_cepacia_GCF_009586235.1.fasta,NZ_CP045235.1,0,0,1000/1000,Burkholderia_cepacia
burkholderia_GCF_009586235.1,Burkholderia_reimsis_GCF_003294055.1.fasta,NZ_CP045235.1,0.0199514,0,490/1000,Burkholderia_reimsis
burkholderia_GCF_009586235.1,Burkholderia_contaminans_GCF_040215475.1.fasta,NZ_CP045235.1,0.0623675,0,156/1000,Burkholderia_contaminans
burkholderia_GCF_009586235.1,Burkholderia_lata_GCF_000012945.1.fasta,NZ_CP045235.1,0.0637124,0,151/1000,Burkholderia_lata
burkholderia_GCF_009586235.1,Burkholderia_aenigmatica_GCF_048627025.1.fasta,NZ_CP045235.1,0.0645437,0,148/1000,Burkholderia_aenigmatica
burkholderia_GCF_009586235.1,Burkholderia_metallica_GCF_001718555.1.fasta,NZ_CP045235.1,0.0656822,0,144/1000,Burkholderia_metallica
burkholderia_GCF_009586235.1,Burkholderia_puraquae_GCF_902859845.1.fasta,NZ_CP045235.1,0.0662649,0,142/1000,Burkholderia_puraquae
burkholderia_GCF_009586235.1,Burkholderia_theae_GCF_048565265.1.fasta,NZ_CP045235.1,0.0662649,0,142/1000,Burkholderia_theae
burkholderia_GCF_009586235.1,Burkholderia_pyrrocinia_GCF_001028665.1.fasta,NZ_CP045235.1,0.0696435,0,131/1000,Burkholderia_pyrrocinia
burkholderia_GCF_009586235.1,Burkholderia_catarinensis_GCF_001883705.2.fasta,NZ_CP045235.1,0.0702918,0,129/1000,Burkholderia_catarinensis
burkholderia_GCF_009586235.1,Burkholderia_cenocepacia_GCF_001718895.1.fasta,NZ_CP045235.1,0.0726524,0,122/1000,Burkholderia_cenocepacia
burkholderia_GCF_009586235.1,Burkholderia_arboris_GCF_038723655.1.fasta,NZ_CP045235.1,0.0751681,0,115/1000,Burkholderia_arboris
burkholderia_GCF_009586235.1,Burkholderia_seminalis_GCF_001718535.1.fasta,NZ_CP045235.1,0.0751681,0,115/1000,Burkholderia_seminalis
burkholderia_GCF_009586235.1,Burkholderia_orbicola_GCF_900100915.1.fasta,NZ_CP045235.1,0.0762985,0,112/1000,Burkholderia_orbicola
burkholderia_GCF_009586235.1,Burkholderia_stabilis_GCF_900240005.1.fasta,NZ_CP045235.1,0.0766828,0,111/1000,Burkholderia_stabilis
burkholderia_GCF_009586235.1,Burkholderia_semiarida_GCF_029268935.1.fasta,NZ_CP045235.1,0.0770708,0,110/1000,Burkholderia_semiarida
burkholderia_GCF_009586235.1,Burkholderia_sola_GCF_905400185.1.fasta,NZ_CP045235.1,0.0790711,0,105/1000,Burkholderia_sola
burkholderia_GCF_009586235.1,Burkholderia_anthinoferrum_GCF_002925705.1.fasta,NZ_CP045235.1,0.0799006,0,103/1000,Burkholderia_anthinoferrum
burkholderia_GCF_009586235.1,Burkholderia_paludis_GCF_000732615.1.fasta,NZ_CP045235.1,0.0816138,0,99/1000,Burkholderia_paludis
burkholderia_GCF_009586235.1,Burkholderia_diffusa_GCF_902499115.1.fasta,NZ_CP045235.1,0.0824989,0,97/1000,Burkholderia_diffusa
burkholderia_GCF_009586235.1,Burkholderia_territorii_GCF_001718335.1.fasta,NZ_CP045235.1,0.0843302,0,93/1000,Burkholderia_territorii
burkholderia_GCF_009586235.1,Burkholderia_ambifaria_GCF_000959545.1.fasta,NZ_CP045235.1,0.0862491,0,89/1000,Burkholderia_ambifaria
burkholderia_GCF_009586235.1,Burkholderia_anthina_GCF_902498995.1.fasta,NZ_CP045235.1,0.0887833,0,84/1000,Burkholderia_anthina
burkholderia_GCF_009586235.1,Burkholderia_latens_GCF_902499045.1.fasta,NZ_CP045235.1,0.0949813,0,73/1000,Burkholderia_latens
cronobacter_GCF_001277215.2,Cronobacter_malonaticus_GCF_001277215.2.fasta,NZ_CP013940.1,0,0,1000/1000,Cronobacter_malonaticus
cronobacter_GCF_001277215.2,Cronobacter_sakazakii_GCF_003516125.1.fasta,NZ_CP013940.1,0.0460045,0,235/1000,Cronobacter_sakazakii
cronobacter_GCF_001277215.2,Cronobacter_universalis_GCF_001277175.1.fasta,NZ_CP013940.1,0.0535266,0,194/1000,Cronobacter_universalis
cronobacter_GCF_001277215.2,Cronobacter_turicensis_GCF_041222865.1.fasta,NZ_CP013940.1,0.0659724,0,143/1000,Cronobacter_turicensis
cronobacter_GCF_001277215.2,Cronobacter_muytjensii_GCF_001277195.1.fasta,NZ_CP013940.1,0.0898429,0,82/1000,Cronobacter_muytjensii
cronobacter_GCF_001277215.2,Cronobacter_dublinensis_GCF_001277235.1.fasta,NZ_CP013940.1,0.0968463,0,70/1000,Cronobacter_dublinensis
ecoli_GCA_003019175.1,Shigella_boydii_GCF_002290485.1.fasta,CP027546.1,0.0135508,0,603/1000,Shigella_boydii
ecoli_GCA_003019175.1,Shigella_sonnei_GCF_002950395.1.fasta,CP027546.1,0.0158335,0,559/1000,Shigella_sonnei
ecoli_GCA_003019175.1,Escherichia_coli_GCF_000005845.2.fasta,CP027546.1,0.0162193,0,552/1000,Escherichia_coli
ecoli_GCA_003019175.1,Shigella_flexneri_GCF_000006925.2.fasta,CP027546.1,0.0200822,0,488/1000,Shigella_flexneri
ecoli_GCA_003019175.1,Escherichia_coli_GCF_000008865.2.fasta,CP027546.1,0.0209501,0,475/1000,Escherichia_coli
ecoli_GCA_003019175.1,Shigella_dysenteriae_GCF_022354085.1.fasta,CP027546.1,0.0227107,0,450/1000,Shigella_dysenteriae
ecoli_GCA_003019175.1,Escherichia_ruysiae_GCF_902498915.1.fasta,CP027546.1,0.0677629,0,137/1000,Escherichia_ruysiae
ecoli_GCA_003019175.1,Escherichia_fergusonii_GCF_020097475.1.fasta,CP027546.1,0.0751681,0,115/1000,Escherichia_fergusonii
ecoli_GCA_003019175.1,Escherichia_whittamii_GCF_014836715.1.fasta,CP027546.1,0.0759181,0,113/1000,Escherichia_whittamii
ecoli_GCA_003019175.1,Escherichia_albertii_GCF_028622335.1.fasta,CP027546.1,0.0857608,0,90/1000,Escherichia_albertii
ecoli_GCA_003019175.1,Escherichia_marmotae_GCF_029962465.1.fasta,CP027546.1,0.0872439,0,87/1000,Escherichia_marmotae
ecoli_GCA_009738455.1,Escherichia_coli_GCF_000008865.2.fasta,CP046527.1,0.00144387,0,942/1000,Escherichia_coli
ecoli_GCA_009738455.1,Shigella_dysenteriae_GCF_022354085.1.fasta,CP046527.1,0.0170111,0,538/1000,Shigella_dysenteriae
ecoli_GCA_009738455.1,Escherichia_coli_GCF_000005845.2.fasta,CP046527.1,0.0224204,0,454/1000,Escherichia_coli
ecoli_GCA_009738455.1,Shigella_boydii_GCF_002290485.1.fasta,CP046527.1,0.0235265,0,439/1000,Shigella_boydii
ecoli_GCA_009738455.1,Shigella_sonnei_GCF_002950395.1.fasta,CP046527.1,0.0239829,0,433/1000,Shigella_sonnei
ecoli_GCA_009738455.1,Shigella_flexneri_GCF_000006925.2.fasta,CP046527.1,0.0263104,0,404/1000,Shigella_flexneri
ecoli_GCA_009738455.1,Escherichia_ruysiae_GCF_902498915.1.fasta,CP046527.1,0.0626325,0,155/1000,Escherichia_ruysiae
ecoli_GCA_009738455.1,Escherichia_fergusonii_GCF_020097475.1.fasta,CP046527.1,0.0744324,0,117/1000,Escherichia_fergusonii
ecoli_GCA_009738455.1,Escherichia_whittamii_GCF_014836715.1.fasta,CP046527.1,0.0744324,0,117/1000,Escherichia_whittamii
ecoli_GCA_009738455.1,Escherichia_albertii_GCF_028622335.1.fasta,CP046527.1,0.0829489,0,96/1000,Escherichia_albertii
ecoli_GCA_009738455.1,Escherichia_marmotae_GCF_029962465.1.fasta,CP046527.1,0.0834041,0,95/1000,Escherichia_marmotae
ecoli_GCA_023823105.1,Escherichia_coli_GCF_000005845.2.fasta,CP090402.1,0.0262266,0,405/1000,Escherichia_coli
ecoli_GCA_023823105.1,Shigella_dysenteriae_GCF_022354085.1.fasta,CP090402.1,0.0263945,0,403/1000,Shigella_dysenteriae
ecoli_GCA_023823105.1,Shigella_boydii_GCF_002290485.1.fasta,CP090402.1,0.0276889,0,388/1000,Shigella_boydii
ecoli_GCA_023823105.1,Shigella_sonnei_GCF_002950395.1.fasta,CP090402.1,0.0282247,0,382/1000,Shigella_sonnei
ecoli_GCA_023823105.1,Shigella_flexneri_GCF_000006925.2.fasta,CP090402.1,0.0295179,0,368/1000,Shigella_flexneri
ecoli_GCA_023823105.1,Escherichia_coli_GCF_000008865.2.fasta,CP090402.1,0.0297077,0,366/1000,Escherichia_coli
ecoli_GCA_023823105.1,Escherichia_ruysiae_GCF_902498915.1.fasta,CP090402.1,0.0639874,0,150/1000,Escherichia_ruysiae
ecoli_GCA_023823105.1,Escherichia_fergusonii_GCF_020097475.1.fasta,CP090402.1,0.0706202,0,128/1000,Escherichia_fergusonii
ecoli_GCA_023823105.1,Escherichia_whittamii_GCF_014836715.1.fasta,CP090402.1,0.0747985,0,116/1000,Escherichia_whittamii
ecoli_GCA_023823105.1,Escherichia_albertii_GCF_028622335.1.fasta,CP090402.1,0.0834041,0,95/1000,Escherichia_albertii
ecoli_GCA_023823105.1,Escherichia_marmotae_GCF_029962465.1.fasta,CP090402.1,0.0867434,0,88/1000,Escherichia_marmotae
kleb_GCF_000240185.1,Klebsiella_pneumoniae_GCF_000240185.1.fasta,NC_016845.1,0,0,1000/1000,Klebsiella_pneumoniae
kleb_GCF_000240185.1,Klebsiella_africana_GCF_020526085.1.fasta,NC_016845.1,0.0482105,0,222/1000,Klebsiella_africana
kleb_GCF_000240185.1,Klebsiella_variicola_GCF_020525545.1.fasta,NC_016845.1,0.0505746,0,209/1000,Klebsiella_variicola
kleb_GCF_000240185.1,Klebsiella_quasivariicola_GCF_020525665.1.fasta,NC_016845.1,0.0563082,0,181/1000,Klebsiella_quasivariicola
kleb_GCF_000240185.1,Klebsiella_quasipneumoniae_GCF_020099175.1.fasta,NC_016845.1,0.0608169,0,162/1000,Klebsiella_quasipneumoniae
kleb_GCF_003812925.1,Klebsiella_oxytoca_GCF_900636985.1.fasta,NZ_CP033844.1,0.00580821,0,794/1000,Klebsiella_oxytoca
kleb_GCF_003812925.1,Klebsiella_michiganensis_GCF_015139575.1.fasta,NZ_CP033844.1,0.0637124,0,151/1000,Klebsiella_michiganensis
kleb_GCF_003812925.1,Klebsiella_pasteurii_GCF_018139045.1.fasta,NZ_CP033844.1,0.0706202,0,128/1000,Klebsiella_pasteurii
kleb_GCF_003812925.1,Klebsiella_grimontii_GCF_042137965.1.fasta,NZ_CP033844.1,0.0709514,0,127/1000,Klebsiella_grimontii
kleb_GCF_015139575.1,Klebsiella_michiganensis_GCF_015139575.1.fasta,NZ_AP022547.1,0,0,1000/1000,Klebsiella_michiganensis
kleb_GCF_015139575.1,Klebsiella_pasteurii_GCF_018139045.1.fasta,NZ_AP022547.1,0.0517248,0,203/1000,Klebsiella_pasteurii
kleb_GCF_015139575.1,Klebsiella_grimontii_GCF_042137965.1.fasta,NZ_AP022547.1,0.0558655,0,183/1000,Klebsiella_grimontii
kleb_GCF_015139575.1,Klebsiella_oxytoca_GCF_900636985.1.fasta,NZ_AP022547.1,0.0639874,0,150/1000,Klebsiella_oxytoca
legionella_GCA_001753085.1,Legionella_pneumophila_GCF_001941585.1.fasta,CP015941.1,0.00294054,0,887/1000,Legionella_pneumophila
myco_GCF_000195955.2,Mycobacterium_tuberculosis_GCF_000195955.2.fasta,NC_000962.3,0,0,1000/1000,Mycobacterium_tuberculosis
myco_GCF_000195955.2,Mycobacterium_canettii_GCF_000253375.1.fasta,NC_000962.3,0.00564181,0,799/1000,Mycobacterium_canettii
ralstonia_GCF_021173085.1,Ralstonia_wenshanensis_GCF_021173085.2.fasta,NZ_CP076413.1,0,0,1000/1000,Ralstonia_wenshanensis
ralstonia_GCF_021173085.1,Ralstonia_chuxiongensis_GCF_024158925.1.fasta,NZ_CP076413.1,0.059819,0,166/1000,Ralstonia_chuxiongensis
ralstonia_GCF_021173085.1,Ralstonia_holmesii_GCF_958347595.1.fasta,NZ_CP076413.1,0.0653942,0,145/1000,Ralstonia_holmesii
ralstonia_GCF_021173085.1,Ralstonia_mojiangensis_GCF_023955645.1.fasta,NZ_CP076413.1,0.0680698,0,136/1000,Ralstonia_mojiangensis
ralstonia_GCF_021173085.1,Ralstonia_edaphi_GCF_958350185.1.fasta,NZ_CP076413.1,0.0726524,0,122/1000,Ralstonia_edaphi
ralstonia_GCF_021173085.1,Ralstonia_flatus_GCF_958439105.1.fasta,NZ_CP076413.1,0.0762985,0,112/1000,Ralstonia_flatus
ralstonia_GCF_021173085.1,Ralstonia_psammae_GCF_958405935.1.fasta,NZ_CP076413.1,0.080322,0,102/1000,Ralstonia_psammae
ralstonia_GCF_021173085.1,Ralstonia_pickettii_GCF_902374465.1.fasta,NZ_CP076413.1,0.0834041,0,95/1000,Ralstonia_pickettii
ralstonia_GCF_021173085.1,Ralstonia_thomasii_GCF_050626975.1.fasta,NZ_CP076413.1,0.0843302,0,93/1000,Ralstonia_thomasii
ralstonia_GCF_021173085.1,Ralstonia_condita_GCF_958405655.1.fasta,NZ_CP076413.1,0.0931964,0,76/1000,Ralstonia_condita
salm_GCA_001652385.2,Salmonella_enterica_GCF_000006945.2.fasta,CP075141.1,0.00442466,0,837/1000,Salmonella_enterica
salm_GCA_001652385.2,Salmonella_bongori_GCF_000252995.1.fasta,CP075141.1,0.0937829,0,75/1000,Salmonella_bongori
salm_GCA_013344545.1,Salmonella_enterica_GCF_000006945.2.fasta,AP020332.1,0.0158335,0,559/1000,Salmonella_enterica
salm_GCA_013344545.1,Salmonella_bongori_GCF_000252995.1.fasta,AP020332.1,0.0949813,0,73/1000,Salmonella_bongori
salm_GCA_019710395.3,Salmonella_enterica_GCF_000006945.2.fasta,CP081189.2,0.00308338,0,882/1000,Salmonella_enterica
salm_GCA_019710395.3,Salmonella_bongori_GCF_000252995.1.fasta,CP081189.2,0.0962153,0,71/1000,Salmonella_bongori
shinella_GCF_020883495.1,Shinella_zoogloeoides_GCF_020883495.1.fasta,NZ_CP086610.1,0,0,1000/1000,Shinella_zoogloeoides
strep1_GCA_001412635.1,Streptococcus_periodonticum_GCF_003963555.1.fasta,CP012805.1,0.0295179,0,368/1000,Streptococcus_periodonticum
strep1_GCA_001412635.1,Streptococcus_anginosus_GCF_900636475.1.fasta,CP012805.1,0.0334751,0,329/1000,Streptococcus_anginosus
strep1_GCA_001412635.1,Streptococcus_vaginalis_GCF_017315345.1.fasta,CP012805.1,0.0363341,0,304/1000,Streptococcus_vaginalis
strep1_GCA_001412635.1,Streptococcus_hominis_GCF_014287335.1.fasta,CP012805.1,0.0436329,0,250/1000,Streptococcus_hominis
strep1_GCA_001412635.1,Streptococcus_constellatus_GCF_016725005.1.fasta,CP012805.1,0.0759181,0,113/1000,Streptococcus_constellatus
strep1_GCA_001412635.1,Streptococcus_intermedius_GCF_900475975.1.fasta,CP012805.1,0.0974869,0,69/1000,Streptococcus_intermedius
strep1_GCA_016724885.1,Streptococcus_dysgalactiae_GCF_016128095.1.fasta,CP068057.1,0.0375603,0,294/1000,Streptococcus_dysgalactiae
strep1_GCA_900475035.1,Streptococcus_pyogenes_GCF_900475035.1.fasta,LS483338.1,0,0,1000/1000,Streptococcus_pyogenes
strep1_GCA_900475035.1,Streptococcus_dysgalactiae_GCF_016128095.1.fasta,LS483338.1,0.0807479,0,101/1000,Streptococcus_dysgalactiae
streppneumo_GCA_000221985.1,Streptococcus_pseudopneumoniae_GCF_000221985.1.fasta,CP002925.1,0,0,1000/1000,Streptococcus_pseudopneumoniae
streppneumo_GCA_000221985.1,Streptococcus_bouchesdurhonensis_GCF_948472335.1.fasta,CP002925.1,0.035622,0,310/1000,Streptococcus_bouchesdurhonensis
streppneumo_GCA_000221985.1,Streptococcus_parapneumoniae_GCF_037076355.1.fasta,CP002925.1,0.047688,0,225/1000,Streptococcus_parapneumoniae
streppneumo_GCA_000221985.1,Streptococcus_pneumoniae_GCF_001457635.1.fasta,CP002925.1,0.0507636,0,208/1000,Streptococcus_pneumoniae
streppneumo_GCA_000221985.1,Streptococcus_thalassemiae_GCF_903645285.1.fasta,CP002925.1,0.0519203,0,202/1000,Streptococcus_thalassemiae
streppneumo_GCA_000221985.1,Streptococcus_toyakuensis_GCF_024346585.1.fasta,CP002925.1,0.0615839,0,159/1000,Streptococcus_toyakuensis
streppneumo_GCA_000221985.1,Streptococcus_hohhotensis_GCF_020089495.2.fasta,CP002925.1,0.0623675,0,156/1000,Streptococcus_hohhotensis
streppneumo_GCA_000221985.1,Streptococcus_humanilactis_GCF_019448275.1.fasta,CP002925.1,0.0623675,0,156/1000,Streptococcus_humanilactis
streppneumo_GCA_000221985.1,Streptococcus_mitis_GCF_001281025.1.fasta,CP002925.1,0.0659724,0,143/1000,Streptococcus_mitis
streppneumo_GCA_000221985.1,Streptococcus_shenyangsis_GCF_006385785.1.fasta,CP002925.1,0.0677629,0,137/1000,Streptococcus_shenyangsis
streppneumo_GCA_000221985.1,Streptococcus_gwangjuensis_GCF_003627155.1.fasta,CP002925.1,0.0723061,0,123/1000,Streptococcus_gwangjuensis
streppneumo_GCA_000221985.1,Streptococcus_symci_GCF_006385165.1.fasta,CP002925.1,0.0740698,0,118/1000,Streptococcus_symci
streppneumo_GCA_000221985.1,Streptococcus_vulneris_GCF_019218685.1.fasta,CP002925.1,0.0790711,0,105/1000,Streptococcus_vulneris
streppneumo_GCA_000221985.1,Streptococcus_chosunensis_GCF_003626515.1.fasta,CP002925.1,0.0807479,0,101/1000,Streptococcus_chosunensis
streppneumo_GCA_000221985.1,Streptococcus_downii_GCF_004353325.1.fasta,CP002925.1,0.0994698,0,66/1000,Streptococcus_downii
streppneumo_GCA_002076835.1,Streptococcus_pneumoniae_GCF_001457635.1.fasta,CP020549.1,0.0145592,0,583/1000,Streptococcus_pneumoniae
streppneumo_GCA_002076835.1,Streptococcus_pseudopneumoniae_GCF_000221985.1.fasta,CP020549.1,0.0503867,0,210/1000,Streptococcus_pseudopneumoniae
streppneumo_GCA_002076835.1,Streptococcus_bouchesdurhonensis_GCF_948472335.1.fasta,CP020549.1,0.0574401,0,176/1000,Streptococcus_bouchesdurhonensis
streppneumo_GCA_002076835.1,Streptococcus_parapneumoniae_GCF_037076355.1.fasta,CP020549.1,0.0588483,0,170/1000,Streptococcus_parapneumoniae
streppneumo_GCA_002076835.1,Streptococcus_thalassemiae_GCF_903645285.1.fasta,CP020549.1,0.0600659,0,165/1000,Streptococcus_thalassemiae
streppneumo_GCA_002076835.1,Streptococcus_toyakuensis_GCF_024346585.1.fasta,CP020549.1,0.0668569,0,140/1000,Streptococcus_toyakuensis
streppneumo_GCA_002076835.1,Streptococcus_mitis_GCF_001281025.1.fasta,CP020549.1,0.0690061,0,133/1000,Streptococcus_mitis
streppneumo_GCA_002076835.1,Streptococcus_humanilactis_GCF_019448275.1.fasta,CP020549.1,0.0693234,0,132/1000,Streptococcus_humanilactis
streppneumo_GCA_002076835.1,Streptococcus_hohhotensis_GCF_020089495.2.fasta,CP020549.1,0.0712856,0,126/1000,Streptococcus_hohhotensis
streppneumo_GCA_002076835.1,Streptococcus_shenyangsis_GCF_006385785.1.fasta,CP020549.1,0.0733545,0,120/1000,Streptococcus_shenyangsis
streppneumo_GCA_002076835.1,Streptococcus_gwangjuensis_GCF_003627155.1.fasta,CP020549.1,0.0762985,0,112/1000,Streptococcus_gwangjuensis
streppneumo_GCA_002076835.1,Streptococcus_symci_GCF_006385165.1.fasta,CP020549.1,0.0790711,0,105/1000,Streptococcus_symci
streppneumo_GCA_002076835.1,Streptococcus_chosunensis_GCF_003626515.1.fasta,CP020549.1,0.0799006,0,103/1000,Streptococcus_chosunensis
streppneumo_GCA_002076835.1,Streptococcus_vulneris_GCF_019218685.1.fasta,CP020549.1,0.0807479,0,101/1000,Streptococcus_vulneris
vibrio_GCA_002953375.1,Vibrio_fluvialis_GCF_001558415.2.fasta,CP014033.1,0.0267335,0,399/1000,Vibrio_fluvialis
vibrio_GCA_002953375.1,Vibrio_furnissii_GCF_006364355.1.fasta,CP014033.1,0.0943778,0,74/1000,Vibrio_furnissii
vibrio_GCA_004355205.1,Vibrio_vulnificus_GCF_002224265.1.fasta,CP037931.1,0.0405854,0,271/1000,Vibrio_vulnificus
vibrio_GCA_004355205.1,Vibrio_floridensis_GCF_021852965.1.fasta,CP037931.1,0.0537328,0,193/1000,Vibrio_floridensis
vibrio_GCA_009665315.1,Vibrio_harveyi_GCF_030060435.1.fasta,CP035693.1,0.0146626,0,581/1000,Vibrio_harveyi
vibrio_GCA_009665315.1,Vibrio_owensii_GCF_002021755.1.fasta,CP035693.1,0.0696435,0,131/1000,Vibrio_owensii
vibrio_GCA_009665315.1,Vibrio_campbellii_GCF_002906475.1.fasta,CP035693.1,0.0862491,0,89/1000,Vibrio_campbellii
vibrio_GCA_009665315.1,Vibrio_jasicida_GCF_002887615.1.fasta,CP035693.1,0.0887833,0,84/1000,Vibrio_jasicida
vibrio_GCA_009665315.1,Vibrio_rotiferianus_GCF_002214395.1.fasta,CP035693.1,0.0898429,0,82/1000,Vibrio_rotiferianus
vibrio_GCA_009665515.2,Vibrio_cholerae_GCF_008369605.1.fasta,CP038178.2,0.0168963,0,540/1000,Vibrio_cholerae
vibrio_GCA_009665515.2,Vibrio_paracholerae_GCF_037672085.1.fasta,CP038178.2,0.0338037,0,326/1000,Vibrio_paracholerae
vibrio_GCA_009665515.2,Vibrio_tarriae_GCF_003311805.1.fasta,CP038178.2,0.0394988,0,279/1000,Vibrio_tarriae
vibrio_GCA_009665515.2,Vibrio_metoecus_GCF_030580635.1.fasta,CP038178.2,0.0816138,0,99/1000,Vibrio_metoecus
vibrio_GCA_009665515.2,Vibrio_mimicus_GCF_900460385.1.fasta,CP038178.2,0.0962153,0,71/1000,Vibrio_mimicus
vibrio_GCA_009763645.1,Vibrio_parahaemolyticus_GCF_000196095.1.fasta,CP046808.1,0.0147665,0,579/1000,Vibrio_parahaemolyticus
vibrio_GCA_009763645.1,Vibrio_diabolicus_GCF_011801455.1.fasta,CP046808.1,0.0872439,0,87/1000,Vibrio_diabolicus
vibrio_GCA_009763645.1,Vibrio_chemaguriensis_GCF_012275705.1.fasta,CP046808.1,0.0920479,0,78/1000,Vibrio_chemaguriensis
vibrio_GCA_009763645.1,Vibrio_antiquarius_GCF_000024825.1.fasta,CP046808.1,0.0931964,0,76/1000,Vibrio_antiquarius
```

Example file for run (mash_err_summary.csv)
```
WARNING: The option p will be ignored with r.
Estimated genome size: 4.86827e+06
Estimated coverage:    1.021
Writing to vibrio_GCA_002953375.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.71095e+06
Estimated coverage:    13.655
Writing to SRR14436834.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 2.04209e+06
Estimated coverage:    1.013
Writing to streppneumo_GCA_000221985.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.27731e+06
Estimated coverage:    1.006
Writing to ralstonia_GCF_021173085.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 6.08401e+06
Estimated coverage:    38.618
Writing to SRR14634837.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.42536e+06
Estimated coverage:    1.014
Writing to kleb_GCF_000240185.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 3.83944e+06
Estimated coverage:    1.028
Writing to vibrio_GCA_009665515.2.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 1.6764e+06
Estimated coverage:    1.017
Writing to strep1_GCA_900475035.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.1855e+06
Estimated coverage:    51.267
Writing to SRR13643280.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.13803e+06
Estimated coverage:    1.073
Writing to vibrio_GCA_004355205.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 2.13538e+06
Estimated coverage:    1.02
Writing to strep1_GCA_016724885.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.87337e+06
Estimated coverage:    1.018
Writing to salm_GCA_013344545.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.80966e+06
Estimated coverage:    1.039
Writing to shinella_GCF_020883495.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.52651e+06
Estimated coverage:    1.005
Writing to cronobacter_GCF_001277215.2.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 2.16858e+06
Estimated coverage:    1.043
Writing to Neisseria_GCF_005221285.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.62892e+06
Estimated coverage:    1.021
Writing to salm_GCA_019710395.3.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 8.37867e+06
Estimated coverage:    1.014
Writing to burkholderia_GCF_009586235.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 3.58356e+06
Estimated coverage:    1.019
Writing to legionella_GCA_001753085.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 1.87933e+06
Estimated coverage:    1.01
Writing to strep1_GCA_001412635.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 2.1644e+06
Estimated coverage:    1.049
Writing to Neisseria_GCF_005221305.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.50018e+06
Estimated coverage:    1.102
Writing to vibrio_GCA_009665315.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.61397e+06
Estimated coverage:    33.473
Writing to SRR7738178.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 3.85075e+06
Estimated coverage:    1.012
Writing to Acinetobacter_GCF_008632635.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.91811e+06
Estimated coverage:    1.01
Writing to kleb_GCF_015139575.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.60158e+06
Estimated coverage:    1.021
Writing to salm_GCA_001652385.2.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 6.71784e+06
Estimated coverage:    51.467
Writing to 82300018-UT-M70330-230725.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.9974e+06
Estimated coverage:    35.528
Writing to SRR7889058.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 4.27903e+06
Estimated coverage:    1.015
Writing to myco_GCF_000195955.2.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.24838e+06
Estimated coverage:    1.008
Writing to ecoli_GCA_023823105.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 1.9613e+06
Estimated coverage:    1.064
Writing to Neisseria_GCA_022869645.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 2.10515e+06
Estimated coverage:    1
Writing to streppneumo_GCA_002076835.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.38637e+06
Estimated coverage:    1.054
Writing to ecoli_GCA_009738455.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.73836e+06
Estimated coverage:    1.004
Writing to kleb_GCF_003812925.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.21677e+06
Estimated coverage:    1.037
Writing to vibrio_GCA_009763645.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.33831e+06
Estimated coverage:    1.091
Writing to ecoli_GCA_003019175.1.msh...
WARNING: The option p will be ignored with r.
Estimated genome size: 5.82178e+06
Estimated coverage:    39.065
Writing to SRR11725329.msh...
```