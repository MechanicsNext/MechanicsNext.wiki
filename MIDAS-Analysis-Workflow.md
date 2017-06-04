# Introduction

This document briefly summarizes the workflow for analyzing far-field HEDM data using [MIDAS](https://www1.aps.anl.gov/science/scientific-software/midas). The workflow consists of four steps for calibrating the detector parameters and one final step for analyzing the actual data.

A template of MIDAS configuration files for calibration can be found in the [Experimentation section](https://github.com/MechanicsNext/MechanicsNext/tree/master/Experimentation/HEDM_MIDAS_calibration_template) of the repo. Note that the specific names of the MIDAS programs used for each calibration change may differ from one version to another. However, these programs can be found by listing the contents of the `~/.MIDAS` folder.

# Analysis workflow

## Step 1: Detector distance and center calibration using CeO<sub>2</sub>

The sample to detector distance (`LSD`), detector center (`BC`), tilts along Y and Z axes (`tilty`, `tiltz`), and some detector distortion parameters (`p0`, `p1`, `p2`) are calibrated using the CeO<sub>2</sub> powder standard. Typically two bright images are taken at &#969; = 0&#176; and &#969; = 180&#176;. Additionally a dark image must be taken. From each bright image, the detector distance and center can be calibrated using the `midas_calibrant` command with the syntax: `midas_calibrant Parameters_CeO2_CalibrantFF.txt`

You can use the [sample input file for this step](https://github.com/MechanicsNext/MechanicsNext/blob/master/Experimentation/HEDM_MIDAS_calibration_template/Step_1_detector_distance_ceo2/Parameters_CeO2_CalibrantFF.txt) and change the wavelength, starting guess for detector distance and center, and file paths. You can start with 0 for tilts and detector distortion parameters.

Repeat this step for the other CeO<sub>2</sub> image. Finally take the average of the following parameters: `LSD`, `BC`, `tilty`, `tiltz`, `p0/p1/p2`. We will use these average values in the next step of the detector calibration.

## Step 2: Friedel pair determination using 301LSS (Steel)

Since CeO<sub>2</sub> data is powder (i.e., it does not have spots), it cannot be used to determine the detector tilt around the beam axis (`tiltx`) and the wedge (deviation of sample rotation axis from the vertical). For this purpose, we need a polycrystal standard. Ruby is one common standard. However, 301L stainless steel used by some groups at APS 1ID and CHESS F2. For ruby or steel, the goal of this step is the same: To find three pairs of spots that come from symmetric Friedel pairs. Friedel pairs are pairs of spots that originate from `(h k l)` and `(-h -k -l)` planes. Symmetric Fridel pairs are separated in &#969; by 180&#176;.

Use the refined detector parameters from Step 1 in the [sample parameter file](https://github.com/MechanicsNext/MechanicsNext/blob/master/Experimentation/HEDM_MIDAS_calibration_template/Step_2_Friedel_pairs_steel/Parameters_SS_FarFieldV2MultiRing.txt) for this step. Change the wavelength, file paths, rings, and thresholds in the parameter file to correspond to the steel or ruby data. Specify only that ring for which bright (but not saturated) spots are available. Run MIDAS using `midas_ff Parameters_SS_FarFieldV2MultiRing.txt 1 1 8`. The command `midas_ff` is for running an actual grain reconstruction analysis. However, in this step, all we need are spot data files (they are csv files in the result (seed) folder and start with name `Radius_`). The second parameter in the command is the parameter file name. Third and fourth parameter are start and end layer respectively. For calibration, they are 1, 1. The last parameter is the number of processors.

This step can take 10-30 minutes depending on the &#969; step size used and rings specified. Once the `Radius_...` files is available, import it in Excel. Sort by the spot intensity (`IMax` column). Look for two pairs of spots such that each pair is separated by 180&#176; in &#969; and the two pairs together form an X. Then find one more Friedel pair. An example of three pairs of spots found this way is shown below. Note that the spots are sorted (ascending) in &#969;.

```
SpotsWedge   1249.267301       125.797883  -137.428348  ### SPOT 1 TO USE FOR WEDGE ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA)
SpotsWedge   1250.816601       1931.102321  43.07878    ### SPOT 2 TO USE FOR WEDGE ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA)
SpotsTX      1172.475209       109.118041  -102.981482  ### SPOT 1 TO USE FOR TILTZ ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA) IN INCREASING OMEGA
SpotsTX      883.132269        1945.060959 -43.231082   ### SPOT 2 TO USE FOR TILTZ ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA)
SpotsTX      1171.906706       1945.965658  77.846335   ### SPOT 3 TO USE FOR TILTZ ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA)
SpotsTX      890.292633        108.256247   137.548646  ### SPOT 4 TO USE FOR TILTZ ANGLE DETERMINATION (X ON DETECTOR FIT2D, Y ON THE DETECTOR FIT2D, OMEGA)
```

## Step 3: Using Friedel pairs to determine tilt and wedge

Use the Friedel pair information obtained in Step 2, together with [sample parameter files for this step](https://github.com/MechanicsNext/MechanicsNext/tree/master/Experimentation/HEDM_MIDAS_calibration_template/Step_3_wedge_tiltx) to determine `tiltx` and `wedge`. Also use the refined detector parameters from Step 1. To determine `tiltx` run `midas_tiltx Parameters_TiltX.txt` and to determine `wedge` run `midas_wedge Parameters_Wedge.txt`. Perform at least two iterations of this step. Each time feed the returned `tiltx` or `wedge` values back in the parameter file.

Now you should have a good calibration for all detector parameters.

## Step 4: Calibration verification

As a first verification, import the calibrated parameters in heXRD GUI. Load the material data and raw GE2/3 files for your data. Select `Show rings` checkbox on the right panel of heXRD. Visually inspect if the rings fall reasonably on the spots in the data. At this point, you can make small tweaks to improve calibration. 

A final verification is to run the steel or ruby data again with all the calibrated parameters. You should get grains with high completeness (> 80%). For steel data, the square cross-section of the specimen should reflect in the grain center-of-mass data.

## Step 5: Data analysis

Actual data analysis is same as Step 4 steel verification.
