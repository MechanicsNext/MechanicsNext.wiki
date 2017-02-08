#Installation
1. First install [Miniconda](https://conda.io/miniconda.html) Python distribution. `wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh`, 'chmod 744 Miniconda2-latest-Linux-x86_64.sh', './Miniconda2-latest-Linux-x86_64.sh'. Follow the prompts.
2. Run Miniconda to see everything setup well. `conda`
3. Add binstar channel to conda. `conda config --add channels http://conda.binstar.org/praxes`  
4. Install hexrd. `conda install hexrd`
5. If everything worked out, you should have hexrd installed and ready to use. `hexrd -V` should show the current version.
6. If you need the very latest heXRD code to do near-field reconstruction, make a new folder for the latest heXRD code. `cd; mkdir hexrd-dev; cd hexrd-dev`.
7. Clone the latest heXRD Github repo. `git clone https://github.com/praxes/hexrd; cd hexrd`.
8. Install it. `python setup.py install`

#Usage