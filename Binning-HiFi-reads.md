## TrioCanu
```
canu \
 -p bin -d bins \
 genomeSize=3.5g \
 gridOptionsbat="--partition=mem" batMemory=1300 \
 gridOptionscns="--partition=mem" cnsMemory=1300 \
 -haplotypeHDA149 /HDA149/fastp/*.fp.fq.gz \
 -haplotypeHDA330 /HDA330/fastp/*.fp.fq.gz \
 -pacbio /F1_PacBio/fastq/*.fastq.gz
```

The different functionalities of Canu are invoked by specifying different parameters. TrioCanu is invoked by supplying two `-haplotype* .fq.gz` arguments. HiCanu is invoked with `-pacbio-hifi`. In the version available at the time of this research (Early 2023, Canu v2.2), TrioCanu and HiCanu are not directly compatible. The workaround is incorrectly specify CLR reads with `-pacbio` which causes Canu to error out during assembly, then to make two new HiCanu scripts. 

The resulting directory is called 'bins'. Within this directory we can find the binned reads under 'haplotype' (bins/haplotype/). In this case, the binned reads are named:
1. haplotype-HDA149.fasta.gz
2. haplotype-HDA330.fasta.gz
3. haplotype-unknown.fasta.gz
