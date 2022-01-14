
## Bash Script
   
   * The job is repeated for each of the 5 assembly output files
   * the first line converts the `.gfa` to a `.fa` with an `awk` command found somewhere
   * then uses bbtools to calculate assembly stats. It is important to specify `-Xmx5g t=4` or bbtools `stats.sh` will not run.
    

```
#!/bin/bash
#SBATCH --job-name=HDA330_half-unknown-reads_STATS
#SBATCH --ntasks-per-node=4
#SBATCH -o "%x_%j.o"
#SBATCH -e "%x_%j.e"

################
module load bbtools
dir='/90daydata/pepper_me_capture/F1_Pepper_Sequencing/TrioCanu_assembly/Dec2021/hifiasm/HDA330_half-unknown-reads'

################
file='HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.hap1.p_ctg'
echo ${file}
awk '/^S/{print ">"$2;print $3}' ${dir}/${file}.gfa > ${dir}/${file}.fa
stats.sh -Xmx5g t=4 in=${dir}/${file}.fa

###############

file='HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.hap2.p_ctg'
echo ${file}
awk '/^S/{print ">"$2;print $3}' ${dir}/${file}.gfa > ${dir}/${file}.fa
stats.sh -Xmx5g t=4 in=${dir}/${file}.fa
###############

file='HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.p_ctg'
echo ${file}
awk '/^S/{print ">"$2;print $3}' ${dir}/${file}.gfa > ${dir}/${file}.fa
stats.sh -Xmx5g t=4 in=${dir}/${file}.fa
###############

file='HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.p_utg'
echo ${file}
awk '/^S/{print ">"$2;print $3}' ${dir}/${file}.gfa > ${dir}/${file}.fa
stats.sh -Xmx5g t=4 in=${dir}/${file}.fa
###############

file='HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.r_utg'
echo ${file}
awk '/^S/{print ">"$2;print $3}' ${dir}/${file}.gfa > ${dir}/${file}.fa
stats.sh -Xmx5g t=4 in=${dir}/${file}.fa
###############
```



## Results
For just primary contigs 
```
HDA330_triobin-hifiasm_half-unknown-reads.asm.bp.p_ctg
A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.3252  0.1747  0.1749  0.3253  0.0000  0.0000  0.0000  0.3496  0.0527

Main genome scaffold total:             653
Main genome contig total:               653
Main genome scaffold sequence total:    3112.262 MB
Main genome contig sequence total:      3112.262 MB     0.000% gap
Main genome scaffold N/L50:             53/16.969 MB
Main genome contig N/L50:               53/16.969 MB
Main genome scaffold N/L90:             96/11.121 MB
Main genome contig N/L90:               96/11.121 MB
Max scaffold length:                    75.156 MB
Max contig length:                      75.156 MB
Number of scaffolds > 50 KB:            423
% main genome in scaffolds > 50 KB:     99.75%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                    653             653   3,112,262,182   3,112,262,182   100.00%
   5 KB                    653             653   3,112,262,182   3,112,262,182   100.00%
  10 KB                    652             652   3,112,253,140   3,112,253,140   100.00%
  25 KB                    604             604   3,111,306,140   3,111,306,140   100.00%
  50 KB                    424             424   3,104,586,015   3,104,586,015   100.00%
 100 KB                    340             340   3,099,427,157   3,099,427,157   100.00%
 250 KB                    315             315   3,095,806,013   3,095,806,013   100.00%
 500 KB                    291             291   3,086,670,931   3,086,670,931   100.00%
   1 MB                    269             269   3,069,683,143   3,069,683,143   100.00%
 2.5 MB                    226             226   2,995,990,749   2,995,990,749   100.00%
   5 MB                    182             182   2,835,365,131   2,835,365,131   100.00%
  10 MB                    112             112   2,326,169,417   2,326,169,417   100.00%
  25 MB                     30              30   1,120,206,053   1,120,206,053   100.00%
  50 MB                      5               5     320,249,610     320,249,610   100.00%
```
