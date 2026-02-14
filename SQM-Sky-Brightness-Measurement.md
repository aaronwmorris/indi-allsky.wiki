# Overview
indi-allsky now has the capability of being used to create objective Sky Quality Meter measurements.

Configuration is available to take periodic exposures at a fixed exposure and gain to objectively measure the amount of light hitting the sensor.

## Raw Magnitude
The average ADU of the central part of the image is taken and a "raw magnitude" calculated using the following formula:

    raw_magnitude = -log10(adu) * 2.5

This results in a negative relative magnitude which can be offset to determine absolute magnitude.

## Magnitude Offset calibration
The magnitude offset is added to the relative, raw magnitude to calculate the absolute magnitude.  Using a calibrated SQM meter is the best possible scenario to determine the offset.

You should wait until a you have a moonless, cloudless, clear night to calibrate.  Let the camera take an SQM exposure to generate a raw magnitude.

Assuming your actual sky magnitude is `21.5` and the raw magnitude generated is `-6.512`.  You would add `21.5` to `abs(-6.512)` which results in `28.012`.  This would be your Magnitude Offset.

You may also use https://www.lightpollutionmap.info/ as the basis for determining the correct offset to determine real magnitude.

## Unity Gain
Unity gain is the gain level for a camera where one electron volt equals one ADU of signal (e-/ADU).  "Brightness" increases relative to the number of photons received.  Unity gain is significant because the ADU measurement is directly proportional to the number of photons received (therefore brightness).

For example, at unity gain... If 100 photons generates one electron volt of signal (1 ADU), 200 photons will result in 2 ADU.  300 photons will be 3 ADU. 

### Camera Unity Gains
| Camera                 | Unity Gain | Note |
| ---------------------- | ---------- | ---- |
| Raspberry Pi HQ Camera | 6.4        | According to AI |
| ZWO ASI676MC/MM        | 82         |      |
| ZWO ASI678MC           | 85         |      |
| ZWO ASI662MC           | 195        |      |
| ZWO ASI462MC           | 90         |      |
| ZWO ASI585MC           | 195        |      |
| ZWO ASI120MC/MM        | 29         |      |
| ZWO ASI220MC           | 68         |      |
| ZWO ASI224MC           | 135        |      |
| ZWO ASI290MC/MM        | 110        |      |
| ZWO ASI174             | 179        |      |
| ZWO ASI385MC           | 135        |      |
