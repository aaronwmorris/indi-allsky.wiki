# General

While you can sync time within indi-allsky, it is much better to just let gpsd handle time sync itself with a GPS module.


## Install gpsd
```
./misc/setup_gpsd.sh
```

## Install ntpsec
```
sudo apt-get install ntpsec
```

## Configure

Add the following to `/etc/ntpsec/ntp.conf`

```
server 127.127.28.0 minpoll 6 maxpoll 6 prefer
fudge 127.127.28.0 refid GPS stratum 1

# Uncomment if not connected to internet
#tos minclock 1 minsane 1
```

# Validation

Use `ntpq -p` to validate time is syncing from GPS.