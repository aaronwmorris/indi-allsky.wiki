indi-allsky works on a wide variety of cameras across several vendors.  Picking the correct gain values is critical to getting the maximum performance of your camera.

| Camera     | Vendor     | Resolution  | Min Gain | Max Gain | Max Analog Gain  | Minimum Exposure | Bits    | Pixels | CFA  |
| ---------- | ---------- | ----------- | -------- | -------- | ---------------- | ---------------- | ------- | ------ | ---- |
| IMX708 (CM3) | RPi      | 4608 x 2592 | 1        | 16       | 16               | 0.00003          |         | 1.4    | BGGR |
| IMX477     | RPi        | 4056 x 3040 | 1        | 16       | 16 ?             | 0.001 ?          | 12      | 1.55   | BGGR |
| IMX378     | Waveshare  | 4056 x 3040 | 1        | 16       | 16 ?             | 0.001 ?          | 12      | 1.55   | BGGR |
| IMX462     |            | 1920 x 1080 |          |          |                  |                  |         | 2.9    | RGGB |
| 64mp Hawkeye |          | 9152 x 6944 |          |          |                  |                  |         | 0.8    | RGGB |
| IMX519     |            | 4656 x 3496 |          |          |                  |                  |         | 1.22   | RGGB |
| ov5647 (CM1) |          | 2592 x 1944 |          |          |                  |                  |         | 1.4    | BGGR |
| IMX219 (CM2) |          | 3280 x 2464 |          |          |                  |                  |         | 1.12   | BGGR |
| IMX296 (gs)  | RPi      | 1456 x 1088 |          |          |                  |                  |         | 3.45   | mono |
| IMX290     |            | 1920 x 1080 |          |          |                  |                  |         | 2.9    | GRBG |
| ASI120MC-S | ZWO        | 1280 x 960  | 0        | 100      | No info          | 0.000064         | 12 (16) | 3.75   | GRBG |
| ASI290MM   | ZWO        | 1936 x 1096 | 0        | 600      | 300              | 0.000032         | 12 (16) | 2.9    |      |
| ASI385MC   | ZWO        | 1936 x 1096 | 0        | 600      | 300              | 0.000032         | 12 (16) | 3.75   | RGGB |
| ASI183MC   | ZWO        | 5472 x 3648 | 0        |          | 270 ?            |                  | 12 (16) | 2.4    | RGGB |
| SV305      | Svbony     | 1920 x 1080 | 0        | 720      | No info          | 0.000029         | 12 (12) | 2.9    | GRBG |
| QHY5LII    | QHY        | 1280 x 960  | 0        | 29       | No info          | 0.000001         | 12      | 3.75   |      |
| Mars C     | Player One | 1944 x 1096 | 0        | 800      | No info          | 0.00001          | 12 (16) | 2.9    | RGGB |
| T7C        | Daytson    | 1280 x 960  | 0        | 100      | No info          | 0.000064         | 12      | 3.75   | GRBG |