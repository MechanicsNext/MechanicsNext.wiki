# Installation

## Latest
1. From the home directory, `cd bins`.
2. Clone the MIDAS Github repo. `git clone https://github.com/marinerhemant/MIDAS; cd MIDAS/FF_HEDM`.
3. Run `sed -i -- 's/\/opt\//\/bins\//g' GetPackages.sh`
4. Install MIDAS. `make local`.
5. `cd Cluster`
6. `sed -i -- 's/\/opt\//\/bins\//g' *.*`
7. Open `sites.conf` and change all occurances of `workDirectory: ${env.HOME}"/swiftwork"` with `workDirectory: ${env.SCRATCH}"/swiftwork"`
8. At the top of the `sites.conf` file set `maxParallelTasks` and `initialParallelTasks` both to 50. At the bottom of the `sites.conf` file, change `maxForeachThreads` to 100.
9. `cd ~/scratch; mkdir swiftwork`
10. Create test job, parameter file etc. Run with following job file.

```
#!/bin/bash

#SBATCH -J MTEST            # Job name
#SBATCH -o MTEST.%j.out     # stdout; %j expands to jobid
#SBATCH -e MTEST.%j.err     # stderr; skip to combine stdout and stderr
#SBATCH -p bkappes          # queue
#SBATCH -N 1                # Number of nodes, not cores (16 cores/node)
#SBATCH -n 16               # Total number of MPI tasks (if omitted, n=N)
#SBATCH -t 12:00:00         # max time

~/.MIDAS/MIDAS_V4_FarField_Layers parameters_00.txt 1 5 1 1 local ghommer@mines.edu
```

## Before February 2017
1. From the home directory, `cd bins`.
2. Clone the MIDAS Github repo. `git clone https://github.com/marinerhemant/MIDAS; cd MIDAS/FF_HEDM`.
3. Install MIDAS. `make local`.
4. Go to `./local` and edit `sites.xml` so that the `jobThrottle` key is set to 0.6.
5. In this step, we will replace the current version of Swift with `Swift 0.95 RC6 swift-r7900 cog-r3908`. Go to `~/.MIDAS/swift/` and delete all the contents of that folder. Download the [older swift version](https://dl.dropboxusercontent.com/u/4101760/swift.zip). Unzip the file. Rename the swift folder to `swift-0.95-RC6`. `cd ..; mv swift/ swift-0.95-RC6/`.
6. Run a trial job. Sample job file --

```
#!/bin/bash

#SBATCH -J MCU            # Job name
#SBATCH -o MCU.%j.out     # stdout; %j expands to jobid
#SBATCH -e MCU.%j.err     # stderr; skip to combine stdout and stderr
#SBATCH -p bkappes        # queue
#SBATCH -N 1              # Number of nodes, not cores (16 cores/node)
#SBATCH -n 16             # Total number of MPI tasks (if omitted, n=N)
#SBATCH -t 04:00:00       # max time

~/.MIDAS/MIDAS_V3_FarFieldLayers Parameters_cubic.txt 1 1 32

```