
PROJECT PLAN

Streptomyces rimosus is a bacterium belonging to the phylum Actinomycetota, utilized in the industrial production of the antibiotic Oxytetracycline.

An alternative strain of Streptomyces rimosus was developed through a mutagenesis process. The notable characteristic of the mutant strain Streptomyces rimosus HP126 is its enhanced production of Oxytetracycline compared to the wild type.

The objective of this project is to perform a de novo assembly of the mutant bacterium's genome to analyze genomic mutations and study differential expression.

DATASET

The genome of Streptomyces rimosus HP126 will be assembled using Nanopore long reads, which will be refined with Illumina short reads. Differential expression analysis will involve mapping Illumina-derived RNA reads from both mutant and wild-type strains to their respective genomes. Riparto da qui
```mermaid
graph TD; 
    
   A[Illumina Short reads quality control]--->|Fast QC|B;
   B[trimming]--->|Trimmomatic|O;
   O[DNA mapping]-->|BWA|D;
   D[Assembly polishing]-->|Pilon|G;
   E[Nanopore long reads assembly]------>|Flye|D;
   H[RNA reads quality control]-------->|Fast QC|F;
   F[RNA mapping]-->|BWA|I; 
   G[Gene annotation]-->|Prokka|P;
   P[assembly quality evaluation]-->|Quast|M;
   P[assembly quality evaluation]-->I;
    I[Read Count]-->|HTseq|L;
    L[Differential expression analysis]-->|DESeq2|DISCUSSION;
    M[Genome comparison]-->|BLAST|N;
    N[Analysis of Transposable elements]-->|repeat masker|DISCUSSION;
  
Z[saturday_13]-->|quality control|W;
W[sunday_14]-->|assembly|Y;
'''
