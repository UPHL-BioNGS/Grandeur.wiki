# Serotyping and other information subworkflow

This subworkflow takes the species information from the [SKANI](https://github.com/bluenote-1577/skani) to set some flags for downstream species-specific processes. 

```mermaid
---
Information Subworkflow
---
flowchart LR
SKANI --> A["determine species"]
A -- if S. pyogenes --> EMMTYPER
A -- if S. pneumoniae --> PBPTYPER
A -- if Legionella --> ELGATO
A -- if Klebsiella or Escherichia --> KLEBORATE
A -- if Escherichia --> SEROTYPEFINDER
A -- if Escherichia --> SHIGAPASS
A -- if Vibrio or Acinetobacter --> KAPTIVE
A -- if Salmonella --> SEQSERO2
A -- if Salmonella --> SEQSERO2S
A -- if Neisseria --> NGMASTER
A -- if Neisseria --> MENINGOTYPE
A -- if Mycobacterium --> DRPRG
A -- if Mycobacterium --> MYKROBE
```

Please note that SHIGAPASS is likely more useful in distinguishing E. coli from Shigella isolates than tools like MASH or SKANI.

## Relevant params with their default values:

```
# to skip all these processes, set this to true
params.skip_extras   = false
```

## Included processes
- [DRPRG](https://github.com/UPHL-BioNGS/Grandeur/wiki/drprg)
- [ELGATO](https://github.com/UPHL-BioNGS/Grandeur/wiki/elgato)
- [EMMTYPER](https://github.com/UPHL-BioNGS/Grandeur/wiki/emmtyper)
- JSON_CONVERT: custom process to convert some json files to tsv
- [KAPTIVE](https://github.com/UPHL-BioNGS/Grandeur/wiki/kaptive)
- [KLEBORATE](https://github.com/UPHL-BioNGS/Grandeur/wiki/kleborate)
- [MENINGOTYPE](https://github.com/UPHL-BioNGS/Grandeur/wiki/meningotype)
- [MYKROBE](https://github.com/UPHL-BioNGS/Grandeur/wiki/mykrobe)
- [NGMASTER](https://github.com/UPHL-BioNGS/Grandeur/wiki/ngmaster)
- [PBPTYPER](https://github.com/UPHL-BioNGS/Grandeur/wiki/pbptyper)
- [SEQSERO2](https://github.com/UPHL-BioNGS/Grandeur/wiki/seqsero2)
- [SEQSERO2S](https://github.com/UPHL-BioNGS/Grandeur/wiki/seqsero2s)
- [SEROTYPEFINDER](https://github.com/UPHL-BioNGS/Grandeur/wiki/serotypefinder)
- [SHIGAPASS](https://github.com/UPHL-BioNGS/Grandeur/wiki/shigapass)
