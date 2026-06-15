# Overview
Gain on a camera is defined as the pre-amplification of the light signal/photons before being converted to a digital value.  Altering gain is a way of increasing or decreasing dynamic range.  Increasing gain (for night time) generally _decreases_ dynamic range to provide better visual representation of the data being received by the camera sensor.  

## Terms
* `Decibel` or `dB` - Logarithmic unit of measurement used to express signal amplification  
* `ISO` - Exponential unit of measurement in camera sensors to express signal amplification
* `ADU` - Analog-to-Digital unit
* `e⁻/ADU` - Indicates the number of photo-electrons required to equal 1 ADU
* `Unity Gain` - The gain setting for a sensor where 1 photo-electron (e⁻/ADU) is converted to 1 ADU
* `Analog Gain` - Native hardware gain amplification
* `Digital Gain` - Software gain amplification

## Analog vs Digital Gain
| Sensor   | Max Analog Gain | ZWO Model | ZWO ASI |
| -------- | --------------- | --------- | ------- |
| AR0130CS |                 | ASI120    |         |
| IMX224   |                 | ASI224    |         |
| IMX290   |                 | ASI290    |         |
| IMX385   |                 | ASI385    |         |
| IMX178   |                 | ASI178    |         |
| IMX183   |                 | ASI183    |         |
| IMX533   |                 | ASI533    |         |
| IMX462   |                 | ASI462    |         |
| IMX678   |                 | ASI678    |         |
| IMX662   |                 | ASI662    |         |
| IMX715   |                 | ASI715    |         |
| IMX485   |                 | ASI485    |         |
| IMX585   |                 | ASI585    |         |
| IMX676   | 30db            | ASI676    | 300     |


## ZWO Gain
Most modern ZWO cameras configure gain in steps of 1/10th of a dB.  A gain of 200 equals 20.0dB of gain.

### ZWO ASI 120
**NEEDS VERIFICATION** These are legacy cameras which do not necessarily follow the standard above.  Gain is expressed in a value of 0 to 100.  Actual unit correlation is unknown.


## libcamera gain
Hard information about gain for libcamera is hard to find.  I believe the modern libcamera versions gain is expressed as 1/100th of ISO.  Gain 1.0 equals ISO 100.

### libcamera legacy
There are old references to gain to ISO conversion, which I believe to no longer be the standard.

```
Algorithm: ISO = (AnalogGain * DigitalGain * 100) / ag_for_iso100

The information I found is that the baseline ISO 100 is a special value ag_for_iso100 which is unique to each sensor model.

ag_for_iso100 is

    1.84 for v2 camera
    2.317 for HQ camera

Digital Gain is almost always 1.0, therefore gain 2.317 is ISO 100 for the HQ Camera.
```

## QHY gain
QHY expresses gain directly in dB.  A gain of 3.0 is equal to 3dB of gain.


## ToupTek gain
ToupTek gain can be converted to dB using the following formula:

```
dB = 20 * log(Gain / 100)
```