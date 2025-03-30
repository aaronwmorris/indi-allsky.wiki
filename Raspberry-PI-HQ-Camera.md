# General

## DPC "Star Eater" Algorithm

Defective Pixel Correction [DPC] is enabled by default on the Raspberry PI HQ camera (IMX477).

```
echo "options imx477 dpc_enable=0" | sudo tee /etc/modprobe.d/imx477.conf

```

Reboot!


### Legacy DPC instructions

DPC can be disabled with the following command on older Raspbian systems

```
sudo vcdbg set imx477_dpc 0
```

## Disable CCM
```
jq 'walk(if type == "object" and has ("rpi.ccm") then (.["x.rpi.ccm"] = .["rpi.ccm"] | del(.["rpi.ccm"])) else . end)' /usr/share/libcamera/ipa/rpi/pisp/imx477.json > /etc/indi-allsky/imx477_no_ccm.json
```