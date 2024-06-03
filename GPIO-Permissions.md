# Overview

Some single board computers do not permit non-root access to GPIO pins.  Allowing non-root access requires a udev rule.

## udev

```
sudo tee /etc/udev/rules.d/99-gpio.rules <<EOF
@reboot root /usr/local/bin/disable_leds.sh >/dev/null 2>&1
SUBSYSTEM=="gpio", KERNEL=="gpiochip*", GROUP="dialout", MODE="0660", TAG+="uaccess"
EOF

```

Reboot!