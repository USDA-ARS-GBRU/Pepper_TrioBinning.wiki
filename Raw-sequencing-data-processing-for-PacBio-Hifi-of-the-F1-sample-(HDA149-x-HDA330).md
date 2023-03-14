# Step 1: Convert bam files to fastq.gz
PacBio Hifi long reads (Sequel IIe) reads arrive as bam files. We need to convert them to fastq with [bedtools bamtofastq](https://bedtools.readthedocs.io/en/latest/content/tools/bamtofastq.html) and then compress them with gzip. 

`bedtools bamtofastq -i $file.bam -fq file.fastq`   
`gzip file.fastq`

