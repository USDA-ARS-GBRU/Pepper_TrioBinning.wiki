# File info
Raw data files are available for download from NCBI under SRA Accession numbers SRR21710630 for HDA149 and SRR21710629 for HDA330 


***

# Step 1: Run [FastQC](https://github.com/s-andrews/FastQC) for quality check
`fastqc /rawdata/*.fq.gz -t 20 -outdir fastqc`    
* `-t 20` sets the number of threads to 20  
* `/rawdata/*.fq.gz` calls all gzipped fastq files in the rawdata directory   
* `-outdir fastqc` writes the corresponding output files in a new directory   
Examine the resulting html files to find where trimming should made, if any

# Step 2: Clean and trim data with [fastp](https://github.com/OpenGene/fastp)
`fastp -i file_R1.fq.gz -I file_R2.fq.gz -o file_R1.fp.fq.gz -O file_R2.fp.fq.gz --length_required 50 --detect_adapter_for_pe --trim_poly_g --trim_front1 12 --trim_front2 12`
* input files are read 1 (file_R1.fq.gz) and read 2 (file_R1.fp.fq.gz)
* trim polyG in 3' ends with `--trim_poly_g`
* trim first 12bp from all reads of both pairs with `--trim_front1 12 --trim_front2 12`   
