indi-allsky works on a wide variety of cameras across several vendors.  Picking the correct gain values is critical to getting the maximum performance of your camera.

You can get information on your camera by running indi-allsky with the following command:
```
./allsky.sh cameraReport
```

| Camera     | Vendor     | Resolution  | Min Gain | Max Gain | Max Analog Gain  | Minimum Exposure | Bits    | Pixels | CFA  |
| ---------- | ---------- | ----------- | -------- | -------- | ---------------- | ---------------- | ------- | ------ | ---- |
| IMX477     | RPi        | 4056 x 3040 | 1        | 16       | 16 ?             | 0.001 ?          | 12      | 1.55   | BGGR |
| IMX378     | Waveshare  | 4056 x 3040 | 1        | 16       | 16 ?             | 0.001 ?          | 12      | 1.55   | BGGR |
| ASI120MC-S | ZWO        | 1280 x 960  | 0        | 100      | No info          | 0.000064         | 12 (16) | 3.75   | GRBG |
| ASI290MM   | ZWO        | 1936 x 1096 | 0        | 600      | 300              | 0.000032         | 12 (16) | 2.9    |      |
| ASI385MC   | ZWO        | 1936 x 1096 | 0        | 600      | 300              | 0.000032         | 12 (16) | 3.75   | RGGB |
| ASI183MC   | ZWO        | 5472 x 3648 | 0        |          | 270 ?            |                  | 12 (16) | 2.4    | RGGB |
| SV305      | Svbony     | 1920 x 1080 | 0        | 720      | No info          | 0.000029         | 12 (12) | 2.9    | GRBG |
| QHY5LII    | QHY        | 1280 x 960  | 0        | 29       | No info          | 0.000001         | 12      | 3.75   |      |
| Mars C     | Player One | 1944 x 1096 | 0        | 800      | No info          | 0.00001          | 12 (16) | 2.9    | RGGB |
| T7C        | Daytson    | 1280 x 960  | 0        | 100      | No info          | 0.000064         | 12      | 3.75   | GRBG |