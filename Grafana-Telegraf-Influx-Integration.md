# General
indi-allsky produces a json file every time an exposure is taken at `/var/lib/indi-allsky/indi_allsky_status.json`.  This file can be consumed by the telegraf agent and added to a remote InfluxDB server.

## Setup
Copy the file `examples/telegraf/indi_file.conf` to `/etc/telegraf/telegraf.d` and restart your telegraf daemon.
```
sudo cp examples/telegraf/indi_file.conf /etc/telegraf/telegraf.d/

sudo systemctl restart telegraf
```

## Dashboard template
The Dashboard json file is located at `examples/telegraf/indi-allsky_Camera_Stats.json`