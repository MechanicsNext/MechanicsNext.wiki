# Introduction

This document briefly summarizes the workflow for analyzing far-field HEDM data using [MIDAS](https://www1.aps.anl.gov/science/scientific-software/midas). The workflow consists of four steps for calibrating the detector parameters and one final step for analyzing the actual data.

A template of MIDAS configuration files for calibration can be found in the [Experimentation section](https://github.com/MechanicsNext/MechanicsNext/tree/master/Experimentation/HEDM_MIDAS_calibration_template) of the repo. Note that the specific names of the MIDAS programs used for each calibration change may differ from one version to another. However, these programs can be found by listing the contents of the `~/.MIDAS` folder.

# Analysis workflow

## Step 1: Detector distance and center calibration using CeO<sub>2</sub>

The sample to detector distance (`LSD`), detector center (`BC`), tilts along Y and Z axes (`tilty`, `tiltz`), and some detector distortion parameters (`p0`, `p1`, `p2`) are calibrated using the CeO<sub>2</sub> powder standard. Typically two bright images are taken at &#969; = 0&#176; and &#969; = 180&#176;. Additionally a dark image must be taken. From each bright image, the detector distance and center can be calibrated using the `midas_calibrant` command with the syntax: `midas_calibrant Parameters_CeO2_CalibrantFF.txt`

You can use the [sample input file for this step](https://github.com/MechanicsNext/MechanicsNext/blob/master/Experimentation/HEDM_MIDAS_calibration_template/Step_1_detector_distance_ceo2/Parameters_CeO2_CalibrantFF.txt) and change the wavelength, starting guess for detector distance and center, and file paths. You can start with 0 for tilts and detector distortion parameters.

Repeat this step for the other CeO<sub>2</sub> image. Finally take the average of the following parameters: `LSD`, `BC`, `tilty`, `tiltz`, `p0/p1/p2`. We will use these average values in the next step of the detector calibration.

## Step 2: Friedel pair determination using 301LSS (Steel)

## Step 3: Using Friedel pairs to determine tilt and wedge

## Step 4: Calibration verification

## Step 5: Data analysis
