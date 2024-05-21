## DNA-seq analysis

### Quality check 

fastqc is the most commonly used tool for NGS data quality checks. More info here https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

``fastqc fastq_file.gz -o out_put_directory
``
### Trimming the adapters

`Trimmomatic`and `cutadapat` are the most commonly used adapter trimming tools. Here is the simple code to run `trimmomatic` in paired end mode in a loop


``
TRIMMO="/home/leen/.linuxbrew/Cellar/trimmomatic/0.38"
TRIMPARAM="ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36". 
PathToTrimmo="/path/to/trimmed/files"

mkdir $PathToTrimmo 
mkdir $PathToBam
mkdir $PathToCount

n=1
IFS=','
while read line
do

>         linearray=( $line )
>         echo $linearray
>         R1=${linearray[3]}
>         Trimout=$(echo $R1 | sed 's/.fastq.gz/.trim.fastq.gz/')
>         isolate=${linearray[1]}
>         echo $R1
>         echo $isolate
>         echo $REF_GFF
> ``echo '#!/bin/bash' > $isolate.submit.sh

> ``echo "trimmomatic SE -threads $n $PathToFastq/$R1 $PathToTrimmo/$Trimout ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36" >> $isolate.submit.sh``
> sbatch -c 1 -p normal.168h $isolate.submit.sh
> done < /path/to/fil/with/fastq/fie/name.csv
> ``


