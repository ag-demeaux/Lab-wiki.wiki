
#  Variant calling using bcftools mpileup 
### _Nhu Tran, last updated: May 2023_

## Indexing the reference 

NOTE: index by bwa would not work, samtools faidx index is needed here

`samtools faidx TAIR10.fasta`

This creates fa.fai file. For clarity sake, note that the columns are: chromsome name, chromosome length, offset of the first base, fasta line length, fasta line length + 1.

## Optional 
Before calling, we need to prepare a text file with the sample names you want (vcf headers). 
Skip this if your sequencing sample names are already what you want to be your vcf headers 

Example: for my samples, the sample name of the vcf will be the "SRR*" part of the "SRR*_sort.bam" files, so:

`sample_names_file="samplenames.txt"` to create an output file

`> "$sample_names_file" ` with the ">" is to make sure the file is initially empty, if you're sure it's empty, just skip that

Putting names to the samplenames.txt file

`for file in *_sort.bam`

`do`

`sample_name=$(basename "$file" _sort.bam)`

`echo "$sample_name" >> "$sample_names_file"`

`done `



## Variant calling 

Here is how mpileup works:
* first use the samtools mpileup tool to pileup our BAM files. ``
* then take all reads at a given position and call variants from the reads covering that position. ``
* after performing the pileup, we then pass the output to bcftools call which will actually call variants. ``

I used a "universal" threshold for quality control here -q 20 and -Q 30 #see below for flag details

`bcftools mpileup -a AD,DP,SP -q 20 -Q 30 -Ou -f $REF \`

`./align/*_sort.bam | bcftools call -v -f GQ,GP \`

`-m -Oz -o ./outputname.vcf.gz`

with REF is path to reference genome file

Then use reheader to rename all the samples 

`bcftools reheader --samples samplenames.txt ./inputname.vcf.gz -o ./outputname_rename.vcf.gz`

###  And this is the vcf file that are ready to proceed with exciting analyses!


## Flags
### Flags of bcftools mpileup:

-v only output variant sites

-a - Annotate the vcf - here we add allelic depth (AD), genotype depth (DP) and strand bias (SP).

-O - the output type, u means no compress for the output.

-f - specify the reference genome to call variants against.

-q - minimum mapping quality for an alignment to be used

-Q - minimum quality for a base to be considered

### Flags of bcftools call:
-f - format fields for the vcf - here they are genotype quality (GQ) and genotype probability (GP).

-v - output variant sites only - i.e. ignore non-variant parts of the reads, which I did not use

-m- use bcftools multiallelic caller

-O- specify the output type, here it is z - i.e. gzipped (compressed) vcf

-o output path
