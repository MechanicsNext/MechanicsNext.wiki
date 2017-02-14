#Installation

1. From the home directory, `cd bins`.
2. Clone the MIDAS Github repo. `git clone https://github.com/marinerhemant/MIDAS; cd MIDAS/FF_HEDM`.
3. Install MIDAS. `make local`.
4. Go to `./local` and edit `sites.xml` to contain the following (main change is setting the scratch directory.)
5. In this step, we will replace the current version of Swift with `Swift 0.95 RC6 swift-r7900 cog-r3908`. Go to `~/.MIDAS/swift/` and delete all the contents of that folder. Download the [older swift version](https://dl.dropboxusercontent.com/u/4101760/swift.zip). Unzip the file. Rename the swift folder to `swift-0.95-RC6`. `cd ..; mv swift/ swift-0.95-RC6/`.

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