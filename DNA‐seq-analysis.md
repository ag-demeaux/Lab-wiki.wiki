## DNA-seq analysis

### Quality check 

fastqc is the most commonly used tool for NGS data quality checks. More info here https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

``fastqc fastq_file.gz -o out_put_directory
``
### Adapter trimming
`trimmomatic` and `cutadapt` are the most commonly used tools for adapter trimming

Here is the code for running trimmomatic in paired end 

```, shell
trimmomatic PE -threads 1 in_R1.fq.gz in_R2.fq.gz out_R1paired.fq.gz out_R1unpaired.fq.gz out_R2paired.fq.gz out_R2unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10 LEADING:10 TRAILING:10 
```

