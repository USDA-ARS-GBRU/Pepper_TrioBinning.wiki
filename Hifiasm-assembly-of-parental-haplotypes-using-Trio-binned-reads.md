# Make an assembly for trio-binned parental haplotypes using [Hifiasm](https://github.com/chhylp123/hifiasm)

## Options
1. Use 32 threads with `-t 32` in hifiasm command and `#SBATCH --ntasks-per-node=32` in the bash header

## Input files
There are two input fasta files for this alignment
1. `haplotype-HDA330.fasta.gz`
   * PacBio reads that Trio-binning identified as belonging to parent HDA330 (they're called 'binned' reads)
2. `first-half_haplotype-unknown.fasta.gz`
   * There were some reads that Trio-binning couldn't assign to either parent and were output as 'haplotype-unknown'. These are reads that are the same for both parents, i.e. genome regions that are the same for each parent. Since both haplotypes (parental genomes) are 1x in the F1 and these shared regions are at 2x, we may need to use only half of the 'haplotype-unknown' file. See here for splitting the fasta in half. 

## Bash script
```
#!/bin/bash
#SBATCH --job-name=Dec2021_hifiasm-HDA330-half-unknown
#SBATCH --nodes=1   # number of nodes
#SBATCH --ntasks-per-node=32   # 2 processor core(s) per node X 2 threads per core
#SBATCH -p gbru-gpu
#SBATCH --mem-per-cpu=10G   # Memory per core, use --mem= for memory per node
#SBATCH --mail-user=eedelore@ncsu.edu   # email address
#SBATCH --mail-type=BEGIN
#SBATCH --mail-type=END
#SBATCH --mail-type=FAIL
#SBATCH --output="%x_%j.o" # job standard output file (%j replaced by job id)
#SBATCH --error="%x_%j.e" # job standard error file (%j replaced by job id

hifiasm='/home/emily.delorean/software/hifiasm/hifiasm'
in='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/TrioCanu_assembly/Dec2021/haplotype'
out='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/TrioCanu_assembly/Dec2021/hifiasm/HDA330_half-unknown-reads'

${hifiasm} -o ${out}/HDA330_triobin-hifiasm_half-unknown-reads.asm -t 32 ${in}/haplotype-HDA330.fasta.gz ${in}/first-half_haplotype-unknown.fasta.gz
```


# Output and Results
## Run times (days-hours:minutes:seconds)
   * 1-21:53:34 with `haplotype-HDA330.fasta.gz` and `first-half_haplotype-unknown.fasta.gz` (exact script shown above)
   * 2-11:13:52 with `haplotype-HDA330.fasta.gz` and `haplotype-unknown.fasta.gz` (all of the unknown/shared reads for both parental haplotypes)
   * 1-06:46:44 with `haplotype-HDA330.fasta.gz` (using only the HDA330 parental haplotype reads)


## Output file types
1. Assembly graph of primary contigs
   * "_This graph includes a complete assembly with long stretches of phased blocks_" 
   * designated with `p_ctg`, for example `HDA149_triobin-hifiasm.asm.bp.p_ctg.gfa` 
      * the above assembly file is 3.0Gb in size
2. Haplotype-resolved processed unitig graph without small bubbles. 
   * "_Small bubbles might be caused by somatic mutations or noise in data, which are not the real haplotype information. Hifiasm automatically pops such small bubbles based on coverage._"
   * designated with `p_utg`, for example `HDA149_triobin-hifiasm.asm.bp.p_utg.gfa`
     * the above assembly file is `3.6Gb` in size

 