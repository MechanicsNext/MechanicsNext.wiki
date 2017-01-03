#Installation

1. `mkdir MIDAS; cd MIDAS`
2. Clone MIDAS from Github `git clone https://github.com/marinerhemant/MIDAS`
3. cd to FF (`cd MIDAS/FF_HEDM`)
4. Now make `local` version of MIDAS FF code: `make local`
5. An error may show about unavailability of `m4` software. In that case, install `m4` as root: `su; apt-get-install m4`.
6. From `/home/software-dev/MIDAS_dev/MIDAS/FF_HEDM/` copy `sites32.xml` file to `./local`. Edit the `sites32.xml` to replace all occurrences of `software-dev` with your username.
7. All MIDAS commands should be available in `~/.MIDAS/` now. You can create aliases for these commands. Add the following lines to the end of `~/.bashrc` file.

```text
# MIDAS aliases
alias midas_FF_cal='~/.MIDAS/MIDAS_V3_FarField_Calibration'       # Calibrate LSD, BC from CeO2
alias midas_FF_tracking='~/.MIDAS/MIDAS_V3_FarFieldTrackGrains'   # Track grains (multiple layers)
alias midas_FF_layers='~/.MIDAS/MIDAS_V3_FarFieldLayers'          # Analyze layers w/o tracking grains
alias midas_FF_tiltx='~/.MIDAS/MIDAS_V3_FarField_TiltX'           # Find tilt from steel, ruby, gold etc
alias midas_FF_wedge='~/.MIDAS/MIDAS_V3_FarField_Wedge'           # Find wedge from steel, ruby, gold etc
```

Now you can use MIDAS using simple commands such as `midas_FF_layers parameters.txt 1 5 32`.
