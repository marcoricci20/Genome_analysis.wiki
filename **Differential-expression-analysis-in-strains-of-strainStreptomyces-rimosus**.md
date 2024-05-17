
**Analysis**



**quality of DNA short**



 
**quality of RNA short** 

module load bioinfo-tools
module load FastQC/0.11.9
fastqc /proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516462_1.fastq.gz \
/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516462_2.fastq.gz \
/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516463_1.fastq.gz \
/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516463_2.fastq.gz \
/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516464_1.fastq.gz \
/proj/uppmax2024-2-7/Genome_Analysis/2_Beganovic_2023/RNA_reads/SRR24516464_2.fastq.gz \
-o /home/ricci/Genome_analysis/intermediate_short_RNA


Flye assembly
**BWA_script for RNA reads**
quality control 
TRIMMOMATIC
BWA DNA
BWA RNA
Pilon polished 
Prokka
Blast
DESeq2...

