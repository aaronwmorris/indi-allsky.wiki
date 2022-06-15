# Overview
Armbian uses a few optimizations to reduce writes to the SDcard such as zram and zlog.  These need to be disabled to have enough space to build the python module packages.

## tmpfs
* Edit ```/etc/fstab```
* Comment out the /tmp mount

## ramlog
* Edit ```/etc/default/armbian-ramlog```
* Set ```ENABLED=false```

## zram (optional)
* Edit ```/etc/default/armbian-zram-config```
* Set ```ENABLED=false```

REBOOT!