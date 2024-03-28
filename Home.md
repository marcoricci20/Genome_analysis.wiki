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
    B[trimming]-->|Trimmomatic|C;
    C[Polishing]-->|Pilon|;
    

'''
''''markdown
text
''''
