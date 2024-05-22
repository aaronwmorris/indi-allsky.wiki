## Raspberry Pi 5
PWM support is not quite working yet.

```
source virtualenv/indi-allsky/bin/activate

pip remove RPi.GPIO

pip install rpi.lgpio
```

### System virtualenv
If your virtualenv uses system python modules, it may be necessary to remove system python packages.  This is not normally required.

```
sudo apt-get remove python3-rpi.gpio python3-lgpio python3-gpiozero python3-pigpio
```