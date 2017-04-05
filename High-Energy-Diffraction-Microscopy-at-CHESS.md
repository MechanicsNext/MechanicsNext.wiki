## Useful commands

1. Running the macro: `udo name-of-the-macro.mac`. A sample macro is [available](https://github.com/MechanicsNext/MechanicsNext/blob/master/Experimentation/HEDM_macros/CHESS_nf_ff_template.mac).
2. Compile a macro so that the functions in it are available for running from the command line: `qdo name-of-the-macro.mac`
3. Starting the NF detector: `sync_ff_off; sync_nf_on`
4. Starting the FF detector: `sync_nf_off; sync_ff_on`
5. A typical NF scan: `slew_ome 0 360 NUMBER_OF_TOTALFRAMES EXPOSURE_TIME`
6. A typical FF scan (360 deg): `slew_ome 0 360 NUMBER_OF_TOLTALFRAMES EXPOSURE_TIME`
7. List current Z-stage position: `wm ramsz`
8. Setting beam height: `set_beam_height HEIGHT_IN_MM`
9. List current slit positions: `ws1`
10. Setting attenuation: `atten ATTEN_VALUE_IN_QUARTER_INCREMENTS`
11. List current attenuation: `watt`
12. Go to force control for RAMS load frame: `rams_force_on`
13. In force control, increase force to N Newton: `mv_force N_NEWTON`
14. Turn off force control: `rams_force_off`
15. Recenter beam to some recognizable feature in the sample using NF live view.
```
sync_ff_off
sync_nf_on
atten 1.5
umv nfbsz -2
nf_stream_on
opens
set_beam_height 0.35
# tweak ramsz until the feature of choice is at the center
tw_ramsz 0.01
# and the set center to 0
set ramsz 0
closes
set_beam_height 0.12
umv nfbsz 0
nf_stream_off
sync_nf_off
```

## Before starting experiment

1. Determine if the sample has a good pattern for DIC. If not, speckle it.
2. Switch to stream mode in DIC GUI. Find rotation angle (ome) for a good face of the sample to be exactly in front of the DIC camera. Make sure that the gauge is centered in the DIC frame. If not change ramsz.
3. Focus the DIC camera and take a few exposures. Change the exposure time until you get an image with good brightness, contrast.
4. Open the images in NCORR 2D DIC software and find the strain distribution in the gauge. Since we are at 0 load, the strains should be zero with very small deviation.
5. Discuss with the beam line scientist which energy would work the best for the sample and the type of data desired. E.g., for near-field, 55.6 keV seems to give brighter images compared to 60 keV for Nickel-Titanium. This is potentially due to a higher flux and a higher scintillator efficiency.
6. Do a test FF exposure with 0.25 s exposure time and attenuators set to ATT = 9 and ATTF = 0. Open the saved GE2 file in heXRD. Look at the intensity of the spots/rings without subtracting dark frame. It should be well below the saturation limit of ~16000 counts.
7. Increase/decrease ATT settings until you get a good pattern.
8. Switch to NF mode. Open slits to 0.25mm. Take a few sample exposures with 6s exposure time. Look at the images in imageJ. Type ctrl+shift+C to open the Adjust Brightness/Contrast dialogue. Click on Auto button. Make sure that the NF scans look bright enough.
9. Load the sample to a reasonable load. Note the displacement. Take a few DIC exposures. Open the images in NCORR. Calculate the strain w.r.t. the no-load DIC exposures. Note the strain. Get the relation between the strain and displacement. You will use this to setup a displacement control experiment in SPEC.
10. **Make sure that omega goes from 0 to 360. If different, make note.**
11. **Ask what is the orientation of the detector w.r.t. lab frame. Make note.**
12. **Insist on doing Ceria calibration. That data is useful for APS codes.**

## During the experiment
1. During NF scan, make sure the TIFF images are being saved. If not, kill the experiment. Type `rams_ff_off` and `rams_nf_on` in the SPEC console. Manually type the NF scan command in the terminal. You can copy+paste that from the macro.
2. During FF scan, open the GE2 files in heXRD. Keep track of the intensity. It should be below 16000 but well above the background. Generally the macro will ask for ATT and ATTF. Enter those values.
3. During loading/unloading. Make sure the load is within bounds and does not suddenly drop to zero. Sudden drop means slipping at grips or fracture. Periodically open DIC images in NCORR and calculate strains w.r.t. the load-free DIC image.

## After experiment
1. Try grain reconstruction using heXRD or APS code.
2. Get load data from SPEC.log using the MATLAB script. Calculate strain from NCORR. Plot stuff.

## Data transfer from CHESS
1. Talk with someone at the CHESS reception and obtain a CLASSE account. CLASSE account is different than a Cornell GuestID or NetID.
2. Once you obtain a CLASSE account, take a look at the [CLASSE computing quick-start guide](https://wiki.classe.cornell.edu/Computing/WebHome?idle=false&passwordModified=true&publicOnly=true).
3. Globus and SCP are [two ways of transferring data](https://wiki.classe.cornell.edu/CHESS/CHESSUsersDataTransfer).
4. SCP seems to work just fine. On the computer where data needs to be transferred, `cd` to the data storage directory and run the `scp` command: `scp -r classe_username@lnx201.classe.cornell.edu:/nfs/chess/raw/current/station/username/* .`. Here `classe_username` is your CLASSE user id, `station` is the beam line (e.g., f2. All lowercase letters.), `username` is the directory name created on the AUX drive for data storage. An example would be: `scp -r paranjape_example@lnx201.classe.cornell.edu:/nfs/chess/raw/current/f2/paranjape/* .`. Data transfer may take several hours or days depending on the network conditions and the amount of data accumulated.