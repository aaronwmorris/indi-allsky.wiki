INDI provides a common interface for configuring astronomy equipment, but each device and vendor has custom options that can be configured via the custom INDI options.

## INDI Debugging
```
{
    "PROPERTIES" : {},
    "SWITCHES" : {
        "DEBUG" : {
            "on"  : ["ENABLE"],
            "off" : ["DISABLE"]
        },
        "DEBUG_LEVEL" : {
            "on"  : ["DBG_ERROR", "DBG_WARNING", "DBG_SESSION", "DBG_DEBUG"],
            "off" : ["DBG_EXTRA_1"]
        },
        "LOGGING_LEVEL" : {
            "on"  : ["LOG_ERROR", "LOG_WARNING", "LOG_SESSION", "LOG_DEBUG"],
            "off" : ["LOG_EXTRA_1"]
        },
        "LOG_OUTPUT" : {
            "on"  : ["CLIENT_DEBUG", "FILE_DEBUG"],
            "off" : []
        }
    }
}
```

## ZWO 8-bit mode
```
{
    "PROPERTIES" : {},
    "SWITCHES" : {
        "CCD_VIDEO_FORMAT" : {
            "on"  : ["ASI_IMG_RAW8"],
            "off" : ["ASI_IMG_RAW16"]
        }
    }
}
```

## Svbony sv305 8-bit mode
```
{
    "PROPERTIES" : {},
    "SWITCHES" : {
        "FRAME_FORMAT" : {
            "on"  : ["FORMAT_RAW8"],
            "off" : ["FORMAT_RAW12"]
        }
    }
}
```

## PlayerOne 8-bit mode
```
{
    "PROPERTIES" : {},
    "SWITCHES" : {
        "CCD_VIDEO_FORMAT" : {
            "on"  : ["POA_RAW8"],
            "off" : ["POA_RAW16"]
        }
    }
}
```

## Touptek High Conversion Gain mode
```
{
    "PROPERTIES" : {
        "TC_HGC_SET" : {
            "HCG Threshold" : 900,
            "HCG/LCG gain ratio" : 4.5
        }
    },
    "SWITCHES" : {
        "TC_HCG_CONTROL" : {
            "on"  : ["GAIN_HIGH"],
            "off" : ["GAIN_LOW", "GAIN_HDR"]
        }
    }
}
```

## Altair raw mode
```
{
    "PROPERTIES": {},
    "SWITCHES": {
        "CCD_CAPTURE_FORMAT": {
            "on": [
                "INDI_RAW"
            ]
        }
    }
}
```

## Altair 224C full resolution
```
{
    "PROPERTIES": {},
    "SWITCHES": {
        "CCD_RESOLUTION": {
            "on": [
                "1280 x 960"
            ]
        },
        "CCD_CAPTURE_FORMAT": {
            "on": [
                "INDI_RAW"
            ]
        }
    }
}
```

## Canon resolution
```
{
    "PROPERTIES" : {
        "CCD_INFO" : {
            "CCD_MAX_X" : 5184,
            "CCD_MAX_Y" : 3456,
            "CCD_PIXEL_SIZE" : 4.3,
            "CCD_BITSPERPIXEL" : 16
        }
    },
    "SWITCHES" : {}
}
```

## CCD cooling
```
{
    "PROPERTIES" : {
        "CCD_TEMP_RAMP" : {
            "RAMP_SLOPE"     : 2,
            "RAMP_THRESHOLD" : 0.2
        },
        "CCD_TEMPERATURE" : {
            "CCD_TEMPERATURE_VALUE" : -5.0
        }
    },
    "SWITCHES" : {}
}
```

## Webcam resolution
```
{
    "PROPERTIES" : {},
    "SWITCHES" : {
        "CAPTURE_VIDEO_SIZE" : {
            "on" : ["1280x720"]
        }
    }
}
```
```
{
    "PROPERTIES": {},
    "SWITCHES": {
        "V4L2_SIZE_DISCRETE": {
            "on": ["1920x1080"]
        }
    }
}
```

## Webcam - IP Camera - Reolink
```
{
    "PROPERTIES": {},
    "TEXT": {
        "ONLINE_PATH": {
            "URL_PATH": "https://10.11.12.13/cgi-bin/api.cgi?cmd=Snap&channel=0&rs=abcdefg123456789&user=username&password=password"
        }
    },
    "SWITCHES": {
        "CAPTURE_DEVICE": {
            "on": ["IP Camera"]
        },
        "ONLINE_PROTOCOL": {
            "on": ["HTTP"],
            "off": ["CUSTOM"]
        }
    }
}
```

## CCD Simulator - Point at M13, cooling, color, custom config
```
{
    "PROPERTIES": {
        "SCOPE_INFO": {
            "FOCAL_LENGTH": 3000,
            "APERTURE": 300
        },
        "EQUATORIAL_PE": {
            "RA_PE": 16.7175,
            "DEC_PE": 36.4233
        },
        "CCD_TEMP_RAMP": {
            "RAMP_SLOPE": 5,
            "RAMP_THRESHOLD": 1
        },
        "CCD_TEMPERATURE": {
            "CCD_TEMPERATURE_VALUE": -1.2
        }
    },
    "SWITCHES": {
        "SIMULATE_BAYER": {
            "on": ["INDI_ENABLED"],
            "off": ["INDI_DISABLED"]
        }
    }
}
```