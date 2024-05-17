
TRIMMO="/home/leen/.linuxbrew/Cellar/trimmomatic/0.38"
TRIMPARAM="ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36"
REF="path/to/ref/genome"
REF_GFF="/path/to/annot/file"


PathToFastq="/path/to/fastq/files"
PathToTrimmo="/path/to/trimmed/files"
PathToBam="/path/to/bam/files"
PathToCount="/path/to/count/files"

`mkdir $PathToTrimmo`
`mkdir $PathToBam`
`mkdir $PathToCount`

