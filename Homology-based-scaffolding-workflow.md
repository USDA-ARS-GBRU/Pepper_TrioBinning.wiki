# Table of contents
Step 0   
Step 1   
Step 2   

# Step 1
Bionano merger creates two outputs, one of the hybrid scaffolds and the other of the sequences that bionano couldn't place. We need to remerge these two fasta files since there were some big contigs in that not-scaffolded.fasta   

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

# Step 1
ls 


