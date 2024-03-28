PROJECT PLAN 
Streptomyces rimosus is a bacterium of phylum actinomycetota that is used for the industrial production of the antibiotic Oxytetracycline.
 An alternative strain of Streptomyces rimosus was created after a process of mutagenesis. The notable characteristics of the mutant strain Streptomyces rimosus HP126 is the higher production of Oxytetracycline in comparison to the wild type.
The goal of this project is to create a de-novo assembly of the mutant bacterium to analyze the genomic mutation and to study the differential expression.

DATASET
The genome of Streptomyces rimosus HP126 will be assembled from Nanopore long reads polished with Illumina short reads. The differential expression will be evaluated mapping on the respective genomes the Illumina derived RNA reads from both mutant and wild type strains.


```mermaid
graph TD;
    
    A[Illumina Short reads quality control]-->|Fast QC|B;
    B[Adapters elimination]-->|Cut_adapt|C;
    C[trimming]-->|Trimmomatic|D;
    D[Assembly polishing]-->|Pilon|G;
    E[Nanopore long reads assembly]---->|Flye|D;
    H[RNA reads quality control]------>|Fast QC|F;
    F[RNA mapping]-->|BWA|I;
    G[Gene annotation]-->|Prokka|F;      
    I[Differential expression analysis]-->|Feature count|L;
    L[Genome comparison]-->|BLAST|M;
    M[Analysis of Transposable elements]-->|repeat masker|DISCUSSION;
  
'''
