After binning reads with [TrioCanu](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Binning-HiFi-reads), we can run HiCanu (or hifiasm) to generate assemblies.

## HiCanu Script for HDA149
```
canu \
 -p HDA149_assembly -d HDA149_assembly \
 genomeSize=3.5g \
 gridOptionsbat="--partition=mem" batMemory=1300 \
 gridOptionscns="--partition=mem" cnsMemory=1300 \
 -pacbio-hifi /bins/haplotype/haplotype-HDA149.fasta.gz /bins/haplotype/haplotype-unknown.fasta.gz
```
* Notice that two bins are specified for each assembly, the corresponding parent and the shared reads (called haplotype-unknown.fasta.gz).
* The assembly (HDA149_assembly.contigs.fasta) is written into the HDA149_assembly directory.   

Also useful is the HDA149_assembly.report in the same directory. The first few lines are:

```
[TRIMMING/READS]
--
-- In sequence store './HDA149_assembly.seqStore':
--   Found 14638388 reads.
--   Found 239631337128 bases (68.46 times coverage).
```



## HiCanu Script for HDA330
```
canu \
 -p HDA330_assembly -d HDA330_assembly \
 genomeSize=3.5g \
 gridOptionsbat="--partition=mem" batMemory=1300 \
 gridOptionscns="--partition=mem" cnsMemory=1300 \
 -pacbio-hifi /bins/haplotype/haplotype-HDA330.fasta.gz /bins/haplotype/haplotype-unknown.fasta.gz
```


## Get assembly statistics
We can get statistics for our assemblies by using [stats.sh from the BBtools suite](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/statistics-guide/). 
```
module load bbtools
stats.sh -Xmx5g t=4 in=HDA149_assembly/HDA149_assembly.contigs.fasta
```