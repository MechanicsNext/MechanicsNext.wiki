# Installation

## After Dec 2016

1. In your home directory, create a new folder for MIDAS. `mkdir MIDAS; cd MIDAS`
2. Clone MIDAS from Github `git clone https://github.com/marinerhemant/MIDAS`
3. cd to FF source directory (`cd MIDAS/FF_HEDM`) and comment out NETCDF line (the line starting with `CFLAGSNETCDF`) in the `Makefile`. Add following line instead: `CFLAGSNETCDF=-I${TACC_NETCDF_INC} -L${TACC_NETCDF_LIB} -lnetcdf`
4. In the terminal, `module load netcdf`
5. Now make MIDAS FF code: `make local`
6. Go to `./local` and edit `sites.xml` to contain the following (main change is setting the scratch directory.)
7. In this step, we will replace the current version of Swift with `Swift 0.95 RC6 swift-r7900 cog-r3908`. Go to `~/.MIDAS/swift/` and delete all the contents of that folder. Download the [older swift version](https://dl.dropboxusercontent.com/u/4101760/swift.zip). Unzip the file.

```text
<?xml version="1.0" encoding="UTF-8"?>
<config xmlns="http://www.ci.uchicago.edu/swift/SwiftSites">

 <pool handle="localhost">
   <execution provider="local"/>
   <filesystem provider="local"/>
   <workdirectory>/scratch/04132/harshad/</workdirectory>
 </pool>

 <pool handle="cluster">
   <execution provider="local"/>
   <!-- Set number of jobs and nodes per job here: -->
   <profile namespace="globus" key="slots">1</profile>
   <profile namespace="globus" key="maxnodes">1</profile>
   <profile namespace="globus" key="nodegranularity">1</profile>
   <profile namespace="globus" key="jobsPerNode">16</profile> <!-- apps per node! -->
   <profile namespace="karajan" key="jobThrottle">0.63</profile> <!-- eg .11 -> 12 -->

   <!-- Set estimated app time (maxwalltime) and requested job time (maxtime) here: -->
   <profile namespace="globus" key="maxWalltime">20:50:00</profile>
   <profile namespace="globus" key="maxtime">172000</profile>  <!-- in seconds! -->

   <!-- Set data staging model and work dir here: -->
   <filesystem provider="local"/>
   <workdirectory>/scratch/04132/harshad/</workdirectory>

   <!-- Typically leave these constant: -->
   <!-- <profile namespace="globus" key="slurm.exclusive">false</profile> -->
   <profile namespace="globus" key="highOverAllocation">100</profile>
   <profile namespace="globus" key="lowOverAllocation">100</profile>
   <profile namespace="karajan" key="initialScore">10000</profile>
 </pool>

</config>
```

No additional changes needed. In the job file make sure to include “module load netcdf/4.3.3.1”.  Do a trial run. A sample job file is below. For now, we need large memory.

```text
#!/bin/bash

#SBATCH -J SSMIDAS          # Job name
#SBATCH -o SSMIDAS.%j.out   # stdout; %j expands to jobid
#SBATCH -e SSMIDAS.%j.err   # stderr; skip to combine stdout and stderr
#SBATCH -p largemem         # queue
#SBATCH -N 1                # Number of nodes, not cores (16 cores/node)
#SBATCH -n 32               # Total number of MPI tasks (if omitted, n=N)
#SBATCH -t 01:00:00         # max time

module load netcdf/4.3.3.1
~/.MIDAS/MIDAS_V3_FarFieldLayers parameters_load0.txt 1 5 16
```

## Before Dec 2016

1. `mkdir MIDAS; cd MIDAS`
2. Clone MIDAS from Github `git clone https://github.com/marinerhemant/MIDAS`
3. cd to FF (`cd MIDAS/FF_HEDM`) and comment out NETCDF line (the line starting with `CFLAGSNETCDF`) in the `Makefile`. Add following line instead: `CFLAGSNETCDF=-I${TACC_NETCDF_INC} -L${TACC_NETCDF_LIB} -lnetcdf`
4. In the terminal, `module load netcdf`
5. Now make MIDAS FF code: `make orthros`
6. Go to `./Orthros` and edit `sites32.xml` to following (main change is setting the scratch directory. You will need to rename `sites320.xml` to `sites32.xml` in case the latter is missing…)
7. Also edit `Orthros/SHMOperators.sh` and `Orthros/SHMOperatorsTracking.sh` to replace `scp` commands with `cp` commands for 16 and 32 cores.
8. Remove commands containing `qstat` from `MIDAS_V3_FarField_Layers`. They do nothing in terms of the actual analysis, but just give information on the progress of the analysis. They work on Orthros, but not on Stampede.
```text
<?xml version="1.0" encoding="UTF-8"?>
<config xmlns="http://www.ci.uchicago.edu/swift/SwiftSites">

 <pool handle="localhost">
   <execution provider="local"/>
   <filesystem provider="local"/>
   <workdirectory>/scratch/04132/harshad/</workdirectory>
 </pool>

 <pool handle="cluster">
   <execution provider="local"/>
   <!-- Set number of jobs and nodes per job here: -->
   <profile namespace="globus" key="slots">1</profile>
   <profile namespace="globus" key="maxnodes">1</profile>
   <profile namespace="globus" key="nodegranularity">1</profile>
   <profile namespace="globus" key="jobsPerNode">32</profile> <!-- apps per node! -->
   <profile namespace="karajan" key="jobThrottle">3.19</profile> <!-- eg .11 -> 12 -->

   <!-- Set estimated app time (maxwalltime) and requested job time (maxtime) here: -->
   <profile namespace="globus" key="maxWalltime">20:50:00</profile>
   <profile namespace="globus" key="maxtime">172000</profile>  <!-- in seconds! -->

   <!-- Set data staging model and work dir here: -->
   <filesystem provider="local"/>
   <workdirectory>/scratch/04132/harshad/</workdirectory>

   <!-- Typically leave these constant: -->
   <!-- <profile namespace="globus" key="slurm.exclusive">false</profile> -->
   <profile namespace="globus" key="highOverAllocation">100</profile>
   <profile namespace="globus" key="lowOverAllocation">100</profile>
   <profile namespace="karajan" key="initialScore">10000</profile>
 </pool>

</config>
```

No additional changes needed. In the job file make sure to include “module load netcdf/4.3.3.1”.  Do a trial run.