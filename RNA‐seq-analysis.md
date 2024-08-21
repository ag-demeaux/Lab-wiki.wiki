# Quality control with fastqc
`fastqc "${file}" -o output_dir -t 4` 
t is the number of threads

# Recommended: _multiqc_ to create nice report


# Trimming adapter with Trimmomatic
`java -jar trimmomatic-0.39.jar PE -threads 12 -phred 33 "$R1" "$R2" \`
`"$base.trimmed.R1P.fastq.gz" "$base.trimmed.R1U.fastq.gz" "$base.trimmed.R2P.fastq.gz" "$base.trimmed.R2U.fastq.gz" \`
`ILLUMINACLIP:TruSeq2-PE.fa:2:30:10 LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:50 `

where R1 and R2 are the read 1 and read2, base is the base name of the input and output. 

# Index reference genome with STAR
`STAR --runThreadN 4 --runMode genomeGenerate --genomeDir /reference_genome_dir/ --genomeFastaFiles reference_genome.fasta --genomeSAindexNbases 8` # adjust the last parameter according to the genome size

## Convert annotation gff file to gtf if needed
`gffread annotation.gff -T -o annotation.gtf`

# Mapping and Counting with STAR 
`STAR --runThreadN 12 --genomeDir "${REFDIR}" --sjdbGTFfile "${REFDIR}/annotation.gtf" --readFilesIn "$R1" "$R2" --readFilesCommand zcat --outFileNamePrefix "${base}" --outSAMtype BAM SortedByCoordinate --quantMode GeneCounts"`


