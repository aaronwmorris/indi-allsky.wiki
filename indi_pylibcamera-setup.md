## Install system packages

```
sudo apt-get install python3-picamera2
```

Note:  It is possible to install `picamera2` in the indi-allsky virtualenv, but it is not possible to install the libcamera python modules.  The above requirement kind of takes care of the modules needed.


## Virtualenv change
System modules must be allowed in the virtualenv

Edit `virtualenv/indi-allsky/pyvenv.cfg` and set `include-system-site-packages = true`

Example:
```
home = /usr/bin
include-system-site-packages = true
version = 3.11.2
executable = /usr/bin/python3.11
command = /usr/bin/python3 -m venv /home/pi/indi-allsky/virtualenv/indi-allsky
```

## Reactivate the virtualenv
```
deactivate
```

## Install indi_pylibcamera
```
source virtualenv/indi-allsky/bin/activate

pip3 install indi-pylibcamera
```