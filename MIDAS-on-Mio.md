#Installation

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