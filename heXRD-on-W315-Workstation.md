#Installing heXRD on a Linux Workstation

1. Install [Miniconda](http://conda.pydata.org/miniconda.html) python distribution.
2. Run Miniconda to see everything setup well.  
`conda`  
3. Add binstar channel to conda.  
`conda config --add channels http://conda.binstar.org/praxes`  
4. Install hexrd.  
`conda install hexrd`
5. If everything worked out, you should have hexrd installed and ready to use.  
`hexrd gui`
6. To update heXRD, `conda update hexrd`