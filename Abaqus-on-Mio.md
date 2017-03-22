# Using Abaqus on Mio Supercomputer at Mines

## Sample job file

```
#!/bin/bash
#SBATCH --job-name="JOBNAME"
#SBATCH --output="JOBNAME.%j.%N.out"
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --export=ALL
#SBATCH --ntasks-per-node=16
#SBATCH -t 4:00:00

# Load modules
module load PrgEnv/intel/13.0.1
module load openmpi/intel/1.6.5
module load PrgEnv/gnu/4.9.2

# Define varianbles
myuser=$(whoami)
export TMPDIR=/u/eu/ei/hparanja/scratch/temp
echo $TMPDIR
cat $0 > scr.$SLURM_JOBID
printenv > env.$SLURM_JOBID
EXE=/opt/abaqus/install/6.13-2/code/bin/abq6132

# Run Abaqus
$EXE inter job=INPUT_FILE_NAME input=INPUT_FILE_NAME user=UMAT_INPUT_FILE_NAME scratch=/u/eu/ei/$myuser/scratch/temp cpus=16 > out.$SLURM_JOBID

# Delete files in /dev/shm (not essential, but good practice)
find /dev/shm -user $myuser -print0 | xargs -0 rm -fr
```
