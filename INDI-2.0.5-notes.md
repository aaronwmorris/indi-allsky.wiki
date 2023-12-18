# ZWO ASI GPSStartLine bug

The ASI SDK 1.31/1.32 introduces some new paramters for some cameras.  The default setting for one of the new settings is incompatible which causes the camera to be unable to change gain and take exposures.

The following settings will correct the issue
```json
{
    "PROPERTIES" : {
        "CCD_CONTROLS" : {
            "GPSStartLine" : 0
        }
    },
    "SWITCHES" : {}
}
```

This bug affects the following cameras:
* ASI224MC