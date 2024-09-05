
Use bbtools to calculate assembly stats. It is important to specify `-Xmx5g t=4` or bbtools `stats.sh` will not run.
    

```
#!/bin/bash
#SBATCH --job-name=STATS
#SBATCH --ntasks-per-node=4
#SBATCH -o "%x_%j.o"
#SBATCH -e "%x_%j.e"

################
module load bbtools

echo ${file}
stats.sh -Xmx5g t=4 in=assembly.fa
```