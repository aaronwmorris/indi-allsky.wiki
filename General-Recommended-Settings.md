# Overview
These settings are general recommendations for camera settings.

1. Set camera to 16-bit RAW mode (if supported)
    * INDI settings can be found here:  https://github.com/aaronwmorris/indi-allsky/wiki/INDI-custom-config
1. Use SCNR [Image tab] to remove the green bias
1. Stretching [Image tab]
    * Standard Deviation Cutoff with cutoff of `2.25`
    * or Midtone Transer Function [MTF] - Shadow cutoff `0.03`
1. Take Dark Frames to remove Hot Pixels
1. Use Image Circle Mask [Processing tab] to remove edges of camera barrel
1. Use the Image Processor to test different image processing settings
    * Requires FITS (RAW) files to test


## Raspberry Pi HQ Camera
https://github.com/aaronwmorris/indi-allsky/wiki/Raspberry-PI-HQ-Camera