# Installation

Download working installation zip file. Unzip to .MIDAS and ~/bins/MIDAS. Replace paths. `sed -i -- 's/\/u\/eu\/ei\/hparanja\//\/u\/cb\/do\/ghommer\//g' *.*`

## Before March 2017: Does not work. 

Error with swift memory usage

1. From the home directory, `cd bins`.
2. Clone the MIDAS Github repo. `git clone https://github.com/marinerhemant/MIDAS; cd MIDAS/FF_HEDM`.
3. Run `sed -i -- 's/\/opt\//\/bins\//g' GetPackages.sh`
4. Install MIDAS. `make local`.
5. `cd Cluster`
6. `sed -i -- 's/\/opt\//\/bins\//g' *.*`
7. Open `sites.conf` and change all occurances of `workDirectory: ${env.HOME}"/swiftwork"` with `workDirectory: ${env.SCRATCH}"/swiftwork"`
8. At the top of the `sites.conf` file set `maxParallelTasks` and `initialParallelTasks` both to 50. At the bottom of the `sites.conf` file, change `maxForeachThreads` to 100.
9. There is probably a typo in the `Cluster/SHMOperators.sh`. At the end of the file, add a line with `cp Spots.bin Data.bin nData.bin ExtraInfo.bin /dev/shm`.
10. `cd ~/scratch; mkdir swiftwork`
11. Create a test job. `cd ~/scratch; mkdir MIDAS_test; cd MIDAS_test`.
12. Copy test files from software-dev account: `scp software-dev@138.67.40.219:/media/beamteam/ANALYSIS/Infrastructure/Mio_MIDAS_test_folder/*.* .`
13. Edit the paths in the top few lines of the `parameters_00.txt` file to point to your account.
14. Run the job: `sbatch steel_00.job`. This should run without errors.
15. Following job file can be used as a template.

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