Writeup courtesy of Prof. Branden Kappes.

At APS we work on beamline 1-ID with Jun-Sang Park, Peter Kenesei, Ali Mashayeki and Roger (last name?). Jon Almer manages Sector 1.

### Before you go

TBW

### Running

The experiments at APS have many requirements, and there is quite a lot of "tribal knowledge" imparted when you run. This is intended to be a reference for some of that knowledge. Please excuse its initial disjointedness.

Several coordinate systems are at play. The most important one is lab coordinates, which is defined by the beam.

    +Z follows the X-ray beam
    +Y is up (toward the ceiling)
    +X is outboard (toward the door of the hutch)

#### Spec

Experiments are controlled through the Spec interface with commands designed and developed by the beamline scientists at APS. These are project-specific, but many of the processes will be similar.

##### Biaxial

Main POC: Garrison Homer

After mounting your sample and getting it roughly aligned along the X-ray beam, a typical HEDM scan involves three steps: 1. alignment, 2. attenuation, 3. HEDM. These assume your scans run from -180&deg; to +180&deg;.

Before taking any steps, be sure your X-ray intensity is in the right ballpark. There is no hard and fast rule for how to do this; experience guides which attenuation to set initially.

###### Alignment

This aligns the center of the sample in the beam. The sample is rotated to four orthogonal positions: -180&deg; and 0&deg; to set the sample X stage and -90&deg; and +90&deg; to set the sample Z stage.

    1. Rotate the sample stage to -180
    2. Scan along X to find the center of the sample

        $ Copen ; dscan mtsXE -3 3 60 0.3 ; Cclose

      Copen and Cclose starts and stops the x-rays, respectively.
      *IF ANYTHING GOES WRONG, OR IF IN DOUBT, RUN Cclose.*

      Generally the dscan command is

        $ dscan [motor] [relative start displ] [relative end displ] [num steps] [exposure]

    3. The resulting curve is automatically loaded into NewPlot. Use this to find the center of the sample. Record this value in the log book.
    4. Repeat steps 1-3 at -90 moving *mtsZE*
    5. Repeat steps 1-3 at 0; moving *mtsXe*
    6. Repeat steps 1-3 at +90; moving *mtsZE*
    7. Set the sample X stage to $(X(-180) + X(0))/2$
    8. Set the sample Z stage to $(Z(-90) + Z(90))/2$

###### Attenuation

This step sets the attenuation to avoid saturating the detector. With dark subtraction, saturation occurs at ~14300; without dark subtraction, ~16364. Practically shoot for final intensities between 8k and 10k when setting attenuation.

There are three attenuators: 51 (ATTEN), 55 (Foil), and 16 (C ATTEN). 16 is a coarse attenuator:

<table>
  <th>
    <td>material</td><td>approx. attenuation</td>
  </th>
  <tr>
    <td>-2</td><td>2x Pb</td><td></td>
  </tr><tr>
    <td>-1</td><td>1x Pb</td><td></td>
  </tr><tr>
    <td> 0</td><td>air</td><td>0x</td>
  </tr><tr>
    <td> 1</td><td>1x Cu</td><td>5x</td>
  </tr><tr>
    <td> 2</td><td>2x Cu</td><td>25x</td>
  </tr><tr>
    <td> 3</td><td>3x Cu</td><td>125x</td>
  </tr><tr>
    <td> 4</td><td>4x Cu</td><td>625x</td>
  </tr><tr>
    <td> 5</td><td>5x Cu</td><td>3125x</td>
  </tr>
</table>

51 are the fine attenuators.

<table>
  <th>
    <td>approx. attenuation (at 88 keV)</td>
  </th>
  <tr>
    <td>1</td><td>1.1x</td>
  </tr><tr>
    <td>2</td><td>1.7x</td>
  </tr><tr>
    <td>3</td><td>2.2x</td>
  </tr><tr>
    <td>4</td><td>3.1x</td>
  </tr><tr>
    <td>8</td><td>23x</td>
  </tr><tr>
    <td>9</td><td>4.6x</td>
  </tr><tr>
    <td>10</td><td>78x</td>
    </tr>
</table>

55 are calibration foils and should not be used for attenuation.

<table>
  <th>
    <td>description</td>
  </th>
  <tr>
    <td>-4</td><td>Pb 0.25mm, 88 keV</td>
  </tr><tr>
    <td>-2</td><td>Re, 76 keV</td>
  </tr><tr>
    <td>-1</td><td>Tb 0.1mm, 52 keV</td>
  </tr><tr>
    <td>0</td><td>air</td>
  </tr><tr>
    <td>1</td><td>Au, 80.7 keV</td>
  </tr><tr>
    <td>3</td><td>Yb, 61.3 keV</td>
  </tr>
</table>

    1. Take a dark image.

        $ set_hydra_FileName dark
        $ fastsweep prrot [ANGLE] [ANGLE+1] 10 0.3
        $ set_hydra_FileName atten

    2. Rotate the sample so it is unimpeded by the load frame.
    3. Adjust attenuators 16 and 51.
    4. Perform a scan over 6 degrees. EXPOSURE is typically 0.3 (in seconds).

        $ fastsweep prrot [ANGLE] [ANGLE+6] 60 [exposure]

    5. Repeat steps 3 and 4 until the intensity, as visualized in heXRD, is around 6000-8000. (Higher for samples with many grains, lower for samples with fewer grains.)
    6. Repeat steps 3 and 4 with 20 degree scans, with a target intensity of 8000-10k.

        $ fastsweep prrot [ANGLE] [ANGLE+20] 200 [exposure]

It is useful to record the file number, attenuator settings maximum observed intensity and angle over which the scan was performed in the log book. Leave a few empty lines in case, through the duration of the run, larger, more intense grains are illuminated and the attenuators must be adjusted.

###### HEDM

With the sample aligned and the attenuation set, running an HEDM scan is a single command:

    $ ge_linescan_hydra [start Y] [stop Y] [Y step] [exposure] [51 atten] [55 atten] [16 atten] [sample name/prefix] [use MTS] [DIC angle]

While this scan proceeds, it is imperative to track the intensity as the files are produced to ensure no saturation occurs in grains newly illuminated grains. (Note: the is also a good opportunity to verify the composition, crystal structure and lattice parameters of your sample.)

