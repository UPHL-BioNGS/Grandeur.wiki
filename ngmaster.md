# NG MASTER

About: |
> In silico multi-antigen sequence typing for Neisseria gonorrhoeae (NG-MAST) and Neisseria gonorrhoeae sequence typing for antimicrobial resistance (NG-STAR).

Documentation : https://github.com/MDU-PHL/ngmaster

Citation : https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000076

Directory tree:
```
ngmaster/
├── sample_ngmaster.csv
└── ngmaster_summary.csv
```

Example file for an individual sample (sample_ngmaster.csv)

```
FILE,SCHEME,NG-MAST/NG-STAR,porB_NG-MAST,tbpB,penA,mtrR,porB_NG-STAR,ponA,gyrA,parC,23S
Neisseria_GCA_022869645.1.fasta,ngmaSTar,-/-,~9606,1632?,29,~155,~-,100,~42,~112,~36
```


Example file for a run (ngmaster_summary.csv)
```
sample,FILE,SCHEME,NG-MAST/NG-STAR,porB_NG-MAST,tbpB,penA,mtrR,porB_NG-STAR,ponA,gyrA,parC,23S
Neisseria_GCA_022869645.1,Neisseria_GCA_022869645.1.fasta,ngmaSTar,-/-,~9606,1632?,29,~155,~-,100,~42,~112,~36
```