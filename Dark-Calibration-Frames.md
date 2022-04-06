# General
indi-allsky fully automates the capture and processing of master dark calibration frames.  Currently, average and sigma clipping methods are supported.

1. Stop indi-allsky service
```
systemctl --user stop indi-allsky
```
2. Activate the indi-allsky python virtual environment
```
source virtualenv/indi-allsky/bin/activate
```
3. Run darks.py to capture and stack dark frames
```
./darks.py sigmaclip
```

* Darks will be generated in 5 second increments for the configured gain and binmode for night, moonmode, and day frames.
    * 10 exposures at each gain/binmode level are used to create the master darks.  The number of frames is configurable with `-C`.
* This operation can take a while depending on your maximum exposure.
    * 15s maximum exposure requires about 16 minutes to generate master darks
    * 60s maximum exposure requires about 1 hour and 10 minutes

## Options

* `average` - Capture and stack dark frames using average vaules
* `sigmaclip` - Capture and stack dark using sigma clipping
* `tempaverage` - Capture and stack (average) a set of dark frames for every 5 degrees of temperature change
* `tempsigmaclip` - Capture and stack (sigma clipping) a set of dark frames for every 5 degrees of temperature change