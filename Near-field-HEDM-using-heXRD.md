Near-field HEDM (NF-HEDM) is a variant of high-energy diffraction microscopy that can provide spatial distribution of crystal orientation (i.e., grain shape) in a polycrystal. NF-HEDM measurements performed at CHESS F2 beamline use a monochromatic X-ray beam with rectangular cross-section. Data analysis to obtain orientation distribution requires than far-field HEDM (FF-HEDM) measurements are also carried out in the same specimen volume and crystal orientations from FF-HEDM are available. This document provides a general overview of the NF-HEDM measurement and subsequent data analysis.

## Overview

In our experience, NF-HEDM work the best when the material has relatively undeformed grains with 10-100 micron grains and the material has high crystal symmetry (e.g., cubic, hexagonal). Following procedure may be taken as a general guide for conducting the measurement.

1. Since NF-HEDM measurements need corresponding FF-HEDM measurements, select appropriate specimen volume based on available time. Divide the volume into a reasonable number of layers based on the grain size. Smaller layer height means less busy FF-HEDM and NF-HEDM data, but longer data acquisition times. For NF-HEDM, the layer size should be less than 500 micron. This is because the beam stop is approximately 540 micron tall and a layer height close to or larger than 500 microns leads to streaking.
2. Select appropriate beam energy so that enough rings are present in both FF-HEDM and NF-HEDM data as well as the spots are well-separated. Particularly for NF-HEDM, make sure that not a lot of spots are obscured by the beam stop.
3. Perform FF-HEDM and NF-HEDM measurements in each layer at each loading step (if doing in-situ testing).
4. Analyze FF-HEDM data using heXRD and obtain crystal orientations present in each layer.
5. Perform NF-HEDM analysis using the orientations and Retiga detector calibration.

<!--Demo files are in `/tmp/x_hp4504/CLASSE_shortcuts/chess_aux/f2/paranjape-589-1/data_reduction_demo`

## CeO2 calibration

1. Load CeO2-0329 data and dark file in heXRD. Set horizontal flip, correct energy etc. Show rings. Tweak LSD, XY center etc. until you get a good visual fit. Click `run fit` to calibrate detector parameters. For `Binned fit` make sure enough `range` is given for the rings.
2. Do for both 0 and 180 degree datasets. Take mean. Save the detector file.
3. Use `ruby_v.yaml` to calibrate ruby. `hexrd find-orientations clean ruby_v.yml`. Make sure `accepted_orientations.dat` for three orientations.
4. Run `hexrd fit-grains ruby_v.yml`
5. Run `jupyter sxcal.ipynb`. In the inputs at the top, enter Ruby grain file input etc. Choose the grain with the highest completeness. Skip to the block where it says *skip to ...* and run it. Run block by block after that.
6. Now use `index_ni_mart.yaml` to find B19' orientations, and then run `fit-grains`.-->

