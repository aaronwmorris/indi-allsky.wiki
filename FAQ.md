<details>
  <summary>Does indi-allsky support my camera?</summary>


***
indi-allsky supports more camera models than any other all sky software.  The answer is almost always "yes" but there are always caveats.

Most astronomy/planetary cameras are well supported.  (In no specific order)
* ZWO (ASI)
* QHY
* Starlight Xpress
* Player One
* Touptek
* Altair
* Svbony

Canon DSLRs are also supported.

Most of the MIPI/CSI camera modules are supported with libcamera on Raspberry Pi 3+ SBCs only.
* imx477 (RaspPi HQ Camera)
* imx378
* imx708 (Camera Module v3)
* Hawkeye (64mp)
* imx219 (Camera Module v1)
* imx296 (Global shutter)
***
</details>

<details>
  <summary>What cameras are not supported?</summary>

Even though these cameras are on the DO NOT USE list, it may still be possible to use them with the `indi_webcam_ccd` server.  However, the cameras will likely be limited to 1 second exposure times and there is little control over image quality from the cameras.

* Avoid any MIPI/CSI camera module connected with a USB adapter.
* Avoid USB web cameras
</details>

