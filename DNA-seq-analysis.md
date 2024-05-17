`cd /data2/leen/CH16_RNA_FASTQ_2020`
`TRIMMO="/home/leen/.linuxbrew/Cellar/trimmomatic/0.38"`
`TRIMPARAM="ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36"`
`REF="path/to/ref/genome"`
`REF_GFF="/path/to/annot/file"`


`PathToFastq="/path/to/fastq/files"`
`PathToTrimmo="/path/to/trimmed/files"`
`PathToBam="/path/to/bam/files"`
`PathToCount="/path/to/count/files"`

`mkdir $PathToTrimmo`
`mkdir $PathToBam`
`mkdir $PathToCount`


`n=4`
`IFS=','`
`while read line`
`do`

        `linearray=( $line )`
        `echo $linearray`
        `R1=${linearray[3]}`
        `Trimout=$(echo $R1 | sed 's/.fastq.gz/.trim.fastq.gz/')`
        `isolate=${linearray[1]}`
        `echo $R1`
        `echo $isolate`
        `echo $REF_GFF`
`echo '#!/bin/bash' > $isolate.submit.sh`
`echo "trimmomatic SE -threads $n $PathToFastq/$R1 $PathToTrimmo/$Trimout ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36" >> $isolate.submit.sh`
`echo "hisat2 -p $n --summary-file hisatsummaryRNA.txt --rna-strandness R -x $REF  -U $PathToTrimmo/$Trimout -S $PathToBam/$isolate.sam" >> $isolate.submit.sh`
`echo "samtools view -bS $PathToBam/$isolate.sam | samtools sort - > $PathToBam/$isolate.bam" >> $isolate.submit.sh`
`echo "htseq-count -i Parent -f bam -a 10 -s reverse -m union $PathToBam/$isolate.bam $REF_GFF > $PathToCount/$isolate.count.txt" >> $isolate.submit.sh`
`sbatch -c 4 -p normal.168h $isolate.submit.sh`
`done < /data2/leen/file_with_RNA_fastqnames.csv`