# 1) Install RagTag structural variant (SV) calling and analysis tools 
   * https://github.com/malonge/RagTag
   * https://scinet.usda.gov/guide/conda/
```
module load miniconda
conda create --name ragtag
environment location: /home/emily.delorean/.conda/envs/ragtag
conda activate ragtag
conda install -c bioconda ragtag
conda deactivate
```

# 2) Ragtag script
   * 
   * The reference and query fasta files can be bgzipped or uncompressed
   * /lustre/project/pepper_me_capture/Cannum_ReferenceFiles/CONFIDENTIAL_Capsicum_annuum_UCD10X_v1.0.fasta.gz 

Get the sequence headers...
`grep ">" CONFIDENTIAL_Capsicum_annuum_UCD10X_v1.0.fasta > CONFIDENTIAL_Capsicum_annuum_UCD10X_v1.0_headers.txt`
and find that there are 8k contigs in addition to the 12 chromosomes..
   let's exclude everything that isn't in the chromosomes by manually deleting the chromosome headers from the txt file

```
#!/bin/bash
#SBATCH --job-name="RagTag_HDA149-bin"
#SBATCH --partition=mem    # large-memory node(s)
#SBATCH -N 1
#SBATCH -n 40
#SBATCH --mail-user=eedelore@ncsu.edu   # email address
#SBATCH --mail-type=BEGIN
#SBATCH --mail-type=END
#SBATCH --mail-type=FAIL
#SBATCH -o "stdout.%j.%N_RagTag_Cedix_Hap1_to_TM-1v3"               # standard out %j adds job number to outputfile name and %N adds the node
#SBATCH -e "stderr.%j.%N_RagTag_Cedix_Hap1_to_TM-1v3"               #optional but it prints our standard error

date
module load miniconda
conda activate ragtag

ref_dir='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/data/RefGenome'
ref='CONFIDENTIAL_Capsicum_annuum_UCD10X_v1.0'

q_dir='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/TrioCanu_assembly/Dec2021/hifiasm/HDA149_bin-reads-only'
query='HDA149_triobin-hifiasm.asm.bp.p_ctg' #.fa

output='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/TrioCanu_assembly/Dec2021/hifiasm/HDA149_bin-reads-only/RagTag'

# scaffold a query assembly
ragtag.py scaffold -t 40 -o ${q_dir}/RagTag/${query}_${ref}.fa ${ref_dir}/{ref}.fasta ${query}.fa


date
```


Amanda's code 

```
#!/bin/bash

#SBATCH --job-name="RagTag_Cedix_Hap1_to_TM-1v3"
#SBATCH -p priority-mem768 --qos=gbru
#SBATCH -N 1
#SBATCH -n 40
#SBATCH -t 7-00:00:00 #walltime
#SBATCH --mail-user=amanda.hulse-kemp@usda.gov #email address
#SBATCH --mail-type=BEGIN
#SBATCH --mail-type=END
#SBATCH --mail-type=FAIL
#SBATCH -o "stdout.%j.%N_RagTag_Cedix_Hap1_to_TM-1v3"               # standard out %j adds job number to outputfile name and %N adds the node
#SBATCH -e "stderr.%j.%N_RagTag_Cedix_Hap1_to_TM-1v3"               #optional but it prints our standard error

date

module load ragtag/1.0.1 #written Sept 2020
module list

###Summary
#Using Minimap2 because I have an easier time tracking what it is doing. I am using it strigently with the throw out small matches flags
#I am doing all Scaffold+unachored contigs against all reference chromosomes only


###Set Variables   #Did not make query variable bc it changes throught script
Threads=40
Minimap2=/software/7/apps/minimap2/2.6/minimap2      #path to minimap2 executable
Nucmer=/software/7/apps/mummer/4.0.0beta2/bin/nucmer    #path to nucmer executable

sample=Cedix

###Correction Module
##Assess with CCS reads only if anything needs to be broken, do not want to make any changes based on the genome - as this is better shape##

###Order and Orient Scaffolds
#Inputs cannot be compressed
#USED DEFAULT GAP SIZE [100]
#dont overwite
#u add suffix to unplaced sequence headers -need downstream
#e exclude this list of reference headers, I am excluding headers that are not TM-1 Chromosomes
#t number of threads to provide minimap2
#o output directory path
#g min inferred gap size
#m maxium inferred gap size

module load bbtools

date

#Running Hap1
#echo Running $sample hap1

#mkdir RagTag
#mkdir ragtag_output_"$sample"hap1_to_TM-1v3

#ragtag.py scaffold -t $Threads -u --aligner $Minimap2 -e /lustre/project/gbru/gbru_fy17_005/assembly/V3_G_hirsutum/Gossypium_hirsutum_var_TM1_V3_release/Gossypium_hirsutum_var_TM1/sequences/Gossypium_hirsutum_var_TM1.mainGenome_notChrNa
mes.txt -o /lustre/project/gbru/gbru_fy17_005/CCS_Scheffler/"$sample"/hifiASM_15_4/RagTag/ragtag_output_"$sample"hap1_to_TM-1v3 /lustre/project/gbru/gbru_fy17_005/assembly/V3_G_hirsutum/Gossypium_hirsutum_var_TM1_V3_release/Gossypium_hir
sutum_var_TM1/sequences/Gossypium_hirsutum_var_TM1.mainGenome.fasta /lustre/project/gbru/gbru_fy17_005/CCS_Scheffler/"$sample"/hifiASM_15_4/Default_2Cell/HifiASM_15_4_"$sample"_2cell.asm.bp.hap1.p_ctg.fasta

#mv -rf ragtag_output_"$sample"hap1_to_TM-1v3/ RagTag/



#echo Running $sample hap2

#mkdir ragtag_output_"$sample"hap2_to_TM-1v3

#ragtag.py scaffold -t $Threads -u --aligner $Minimap2 -e /lustre/project/gbru/gbru_fy17_005/assembly/V3_G_hirsutum/Gossypium_hirsutum_var_TM1_V3_release/Gossypium_hirsutum_var_TM1/sequences/Gossypium_hirsutum_var_TM1.mainGenome_notChrNa
mes.txt -o /lustre/project/gbru/gbru_fy17_005/CCS_Scheffler/"$sample"/hifiASM_15_4/RagTag/ragtag_output_"$sample"hap2_to_TM-1v3 /lustre/project/gbru/gbru_fy17_005/assembly/V3_G_hirsutum/Gossypium_hirsutum_var_TM1_V3_release/Gossypium_hir
sutum_var_TM1/sequences/Gossypium_hirsutum_var_TM1.mainGenome.fasta /lustre/project/gbru/gbru_fy17_005/CCS_Scheffler/"$sample"/hifiASM_15_4/Default_2Cell/HifiASM_15_4_"$sample"_2cell.asm.bp.hap2.p_ctg.fasta

#mv -rf ragtag_output_"$sample"hap2_to_TM-1v3/ RagTag/

#Run stats on final files with bbtools

echo Running bbtools stats on $sample hap1

stats.sh -Xmx256g in=RagTag/ragtag_output_"$sample"hap1_to_TM-1v3/ragtag.scaffolds.fasta out=RagTag/ragtag_output_"$sample"hap1_to_TM-1v3/ragtag.scaffolds.fasta.bbtools.stats

echo Running bbtools stats on $sample hap2

stats.sh -Xmx256g in=RagTag/ragtag_output_"$sample"hap2_to_TM-1v3/ragtag.scaffolds.fasta out=RagTag/ragtag_output_"$sample"hap2_to_TM-1v3/ragtag.scaffolds.fasta.bbtools.stats

date
```