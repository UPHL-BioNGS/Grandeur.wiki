# roary

About: |
> Roary is a high speed stand alone pan genome pipeline, which takes annotated assemblies in GFF3 format (produced by Prokka) and calculates the pan genome. 

Documentation : https://github.com/sanger-pathogens/Roary

Citation : 
> "Roary: Rapid large-scale prokaryote pan genome analysis",
Andrew J. Page, Carla A. Cummins, Martin Hunt, Vanessa K. Wong, Sandra Reuter, Matthew T. G. Holden, Maria Fookes, Daniel Falush, Jacqueline A. Keane, Julian Parkhill,
Bioinformatics, (2015). doi: http://dx.doi.org/10.1093/bioinformatics/btv421

Directory tree:
```
roary/
├── accessory_binary_genes.fa
├── accessory_binary_genes.fa.newick
├── accessory_graph.dot
├── accessory.header.embl
├── accessory.tab
├── blast_identity_frequency.Rtab
├── clustered_proteins
├── core_accessory_graph.dot
├── core_accessory.header.embl
├── core_accessory.tab
├── core_alignment_header.embl
├── core_gene_alignment.aln
├── gene_presence_absence.csv
├── gene_presence_absence.Rtab
├── number_of_conserved_genes.Rtab
├── number_of_genes_in_pan_genome.Rtab
├── number_of_new_genes.Rtab
├── number_of_unique_genes.Rtab
├── pan_genome_reference.fa
└── summary_statistics.txt

```

Example files:

summary_statistics.txt
```
Core genes      (99% <= strains <= 100%)        2400
Soft core genes (95% <= strains < 99%)  0
Shell genes     (15% <= strains < 95%)  1506
Cloud genes     (0% <= strains < 15%)   0
Total genes     (0% <= strains <= 100%) 3906
```

core_gene_alignment.aln is the fasta file for downstream analyses.