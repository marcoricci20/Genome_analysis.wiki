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
    B-Cut_adapt, samtools
    A[Illumina Short reads quality control]-->|Fast QC|B;
    B[trimming]-->|Trimmomatic|C;
    C[Illumina Short reads]-->|Pilon|G;
    G[Polished assebly];
    E[Nanopore long reads]-->|Flye|F;
    F[Long reads assembly]--->|Pilon|G;
    H[RNA-reads]-->|feature count|
       
    Annotation  Prokka gene annotation fa tutto lui
'''
''''markdown
text
''''
