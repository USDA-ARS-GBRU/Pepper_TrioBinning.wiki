# Welcome to the Pepper Trio-binning wiki

Here's the workflow from start to finish of how we assembled the _Capsicum annuum_ HDA149 and HDA330 genomes. This method uses trio-binning. A trio is made of long read sequencing on an individual and short read sequencing on its two parents. In our experiment, double haploid cultivar HDA149 is the maternal parent, double haploid cultivar HDA330 is the paternal parent, and the heterozygous individual is a single F1 plant of the HDA149 x HDA330. The end result was two fully phased genome assemblies corresponding to HDA149 and HDA330.  

The first step is processing of the raw sequencing data. We had PacBio HiFi reads of the F1 and Illumina paired-end short reads for HDA149 and HDA330. Our PacBio HiFi reads were cleaned for adapter with HiFiadapterFilt. Our Illumina short reads [quality checked and trimmed](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Parental-short-read-sequence-data-processing) with fastp.  

# Data
Parental short read [quality check and trimming](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Parental-short-read-sequence-data-processing) 

F1 PacBio HiFi reads [filtered for adapters](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/)

# Genome Assembly
Trio-binning genome assembly was performed with TrioCanu and Hifiasm. 
![image](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/assets/40173705/7a55fd38-ea6c-4ac9-bb65-7ea75b7ca92b)


[Assembly binned reads with Hifiasm](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Hifiasm-assembly-of-parental-haplotypes-using-Trio-binned-reads)



***


# Scaffolding



***

# Assembly quality metrics
### [Calculate Assembly Statistics](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Calculate-Assembly-Statistics-(and-convert-.gfa-to-.fasta))

### [LTR Assembly Index]()