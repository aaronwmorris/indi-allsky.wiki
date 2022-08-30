# General
Please read the instructions on the Waveshare site
* IMX477 - https://www.waveshare.com/wiki/IMX477_12.3MP_Camera
* IMX378 - https://www.waveshare.com/wiki/IMX378-190_12.3MP_Camera

## Manual instructions
Camera auto-detection may not detect the camera.  You may need to manual load the overlay for your camera.

### IMX477
Add to `/boot/config.txt`
```
dtoverlay=imx477
```

### IMX378
Add to `/boot/config.txt`
```
dtoverlay=imx378
```