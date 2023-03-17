# Table of contents
Step 0   
Step 1   
Step 2   

![](https://github.com/USDA-ARS-GBRU/Pepper_TrioBinning/blob/main/Figure%201B%20-%20Scaffolding%20Workflow%20smaller.jpg)

# Input data
**Bionano Assemblies**    
TrioHifi_HDA149_Bionano_NGScontigs_HYBRID_SCAFFOLD_**SCAFFOLDED**.fasta       
TrioHifi_HDA149_Bionano_NGScontigs_HYBRID_SCAFFOLD_**NOT_SCAFFOLDED**.fasta        
TrioHifi_HDA330_Bionano_NGScontigs_HYBRID_SCAFFOLD_**SCAFFOLDED**.fasta        
TrioHifi_HDA330_Bionano_NGScontigs_HYBRID_SCAFFOLD_**NOT_SCAFFOLDED**.fasta      

**Contig Level Assemblies**   
TrioHifi_HDA149.fasta    
TrioHifi_HDA330.fasta   
TrioCanu_HDA149.fasta   
TrioCanu_HDA330.fasta   

# Step 1
Bionano merger creates two outputs, one of the hybrid scaffolds and the other of the sequences that bionano couldn't place. We need to remerge these two fasta files since there were some big contigs in that not-scaffolded.fasta. Then we will scaffold our contigs to the Bionano Assembly.  

Input data


**Moosh the scaffolded and unscaffolded sequences into one fasta**
```
cat TrioHifi-HDA149_Bionano_NGScontigs_HYBRID_SCAFFOLD_SCAFFOLDED.fasta TrioHifi-HDA149_Bionano_NGScontigs_HYBRID_SCAFFOLD_NOT_SCAFFOLDED.fasta > STEP_1/HDA149_temp.fasta
```
**Add sample prefix to beginning of each sequence header**   
with bbtools bbrename.sh
```
bbrename.sh -Xmx5g in=STEP_1/HDA149_temp.fasta out=STEP_1/HDA149_TC-HF-BN-all.fasta prefix=HDA149 addprefix=t
```

**index it**
```
samtools faidx STEP_1/HDA149_TC-HF-BN-all.fasta
```

**get the stats**   
with bbtools stats.sh
```
stats.sh -Xmx5g t=4 in=STEP_1/HDA149_TC-HF-BN-all.fasta > STEP_1/HDA149_TC-HF-BN-all_STATS.txt
```

**Exclude sequences less than 10 kb from Bionano fasta (these aren't going to help scaffold)**
```
reformat.sh in=../2022_ultimate-scaffold/STEP_1/HDA149_TC-HF-BN-all.fasta out=STEP_1/HDA149_TC-HF-BN-filtered.fasta minlength=10000
```

**get the new stats**
```
stats.sh -Xmx5g t=4 in=STEP_1/HDA149_TC-HF-BN-filtered.fasta > STEP_1/STATS_HDA149_TC-HF-BN-filtered.txt
```

**Scaffold contigs to Bionano assembly**   
TrioCanu_HDA149    
TrioHifi_HDA149   
TrioCanu_HDA330   
TrioHifi_HDA330   

```
ragtag.py scaffold -t 20 -u -w -o STEP_2/TrioCanu_HD149 STEP_1/HDA149_TC-HF-BN-filtered.fasta  
```
Format   
`software tool -threads -o (output_directory) (reference_assembly) (query_assembly)`     
* Set threads to 20 with `-t 20` 
* Set output directory with `-o STEP_2/TrioCanu_HD149`
* Provide input reference genome (Bionano assembly) `STEP_1/HDA149_TC-HF-BN-filtered.fasta`
* Provide input query assembly to be scaffolded with  


# Step 2


