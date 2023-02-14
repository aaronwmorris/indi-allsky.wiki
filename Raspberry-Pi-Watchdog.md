# Raspberry Pi 3 (and newer)

As root, create /etc/systemd/system.conf.d

```bash
sudo mkdir /etc/systemd/system.conf.d
```

Create /etc/systemd/system.conf.d/watchdog.conf
```bash
sudo tee /etc/systemd/system.conf.d/watchdog.conf <<EOF
[Manager]
RuntimeWatchdogSec=10
ShutdownWatchdogSec=10min 
EOF

```

Reboot!