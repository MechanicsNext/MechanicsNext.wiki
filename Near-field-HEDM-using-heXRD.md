<!--Demo files are in `/tmp/x_hp4504/CLASSE_shortcuts/chess_aux/f2/paranjape-589-1/data_reduction_demo`

## CeO2 calibration

1. Load CeO2-0329 data and dark file in heXRD. Set horizontal flip, correct energy etc. Show rings. Tweak LSD, XY center etc. until you get a good visual fit. Click `run fit` to calibrate detector parameters. For `Binned fit` make sure enough `range` is given for the rings.
2. Do for both 0 and 180 degree datasets. Take mean. Save the detector file.
3. Use `ruby_v.yaml` to calibrate ruby. `hexrd find-orientations clean ruby_v.yml`. Make sure `accepted_orientations.dat` for three orientations.
4. Run `hexrd fit-grains ruby_v.yml`
5. Run `jupyter sxcal.ipynb`. In the inputs at the top, enter Ruby grain file input etc. Choose the grain with the highest completeness. Skip to the block where it says *skip to ...* and run it. Run block by block after that.
6. Now use `index_ni_mart.yaml` to find B19' orientations, and then run `fit-grains`.-->

