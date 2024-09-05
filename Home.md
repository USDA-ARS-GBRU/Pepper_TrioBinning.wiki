# Welcome to the Pepper Trio-binning wiki

Here's the workflow from start to finish of how we assembled the _Capsicum annuum_ HDA149 and HDA330 genomes in our [2023 study](https://www.frontiersin.org/articles/10.3389/fpls.2023.1184112/full). This method uses trio-binning to fully resolve the haplotypes of each cultivar. A trio is made of long read sequencing on an individual and short read sequencing on its two parents. In our experiment, double haploid cultivar HDA149 is the maternal parent, double haploid cultivar HDA330 is the paternal parent, and the heterozygous individual is a single F1 plant of the HDA149 x HDA330. The end result was two fully phased genome assemblies corresponding to HDA149 and HDA330.  

![image](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/assets/40173705/238fb1a5-7378-432b-b97b-2d0443c2cdfe)


The first step is processing of the raw sequencing data. We had PacBio HiFi reads of the F1 and Illumina paired-end short reads for HDA149 and HDA330. Our PacBio HiFi reads were cleaned for adapter with HiFiadapterFilt. Our Illumina short reads [quality checked and trimmed](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/1.-Parental-short-read-sequence-data-processing) with fastp.  

# Data
The first step is processing of the raw sequencing data. We had PacBio HiFi reads of the F1 and Illumina paired-end short reads for HDA149 and HDA330. Our PacBio HiFi reads were cleaned for adapter with HiFiadapterFilt. Our Illumina short reads [quality checked and trimmed](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Parental-short-read-sequence-data-processing) with fastp. 

We also need to filter adapters from the HiFi reads. Some runs of HiFi sequencing has no adapter contamination, but it's best practice to check and filter. This data does have some contamination. [Filtering code here](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Clean-HiFi-reads/)

# Genome Assembly
Trio-binning genome assembly was performed with TrioCanu and Hifiasm. 



[Assembly binned reads with Hifiasm](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Hifiasm-assembly-of-parental-haplotypes-using-Trio-binned-reads)



***


# Scaffolding
Contig level assemblies were scaffolded using [this workflow](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Homology-based-scaffolding-workflow).
![image](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/assets/40173705/71605648-d99a-44d7-ae15-5aa5f3132b7e)



***

# Assembly quality metrics
Quality of the final assemblies was measured with [Assembly statistics](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Calculate-Assembly-Statistics-(and-convert-.gfa-to-.fasta), [LTR Assembly Index](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/wiki/Calculate-LAI) and Busco. 
