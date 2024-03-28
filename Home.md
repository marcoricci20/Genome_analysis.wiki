Welcome to the Genome_analysis wiki!
PROJECT 
denovo pacbio
illumina correction
We will assemble de-novo the genome
repeatmasker bacteria database del reference e del nuovo
Trova i locus candidati blastali con RNA-seq
Contali, poi prendi 2-3 geni housekeeping e confronta la conta nelle 2 specie.
info about raw reads
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE232318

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
