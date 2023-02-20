# General
Reducing disk I/O on SD and MMC class storage devices can significantly extend their lifetime.

You can monitor per-process disk IO with `sudo iotop -oPa`

## journald
systemd journald logging contributes to a significant amount of disk I/O.  Changing the storage to `volatile` only logs to memory.  This can result in an **80% reduction** of IOs on a standard all sky system.

![Screenshot_20221220_232400](https://user-images.githubusercontent.com/17464290/219992022-acdb5ed3-acab-4ead-9796-067ddb75e05f.jpg)


```bash
sudo mkdir /etc/systemd/journald.conf.d

sudo tee /etc/systemd/journald.conf.d/25-volatile.conf <<EOF
[Journal]
Storage=volatile
Compress=yes
RateLimitIntervalSec=30s
RateLimitBurst=10000
SystemMaxUse=20M
EOF

sudo systemctl restart systemd-journald 
```

## Decrease swappiness
This will decrease the rate at which the Linux kernel will swap out memory pages to the swap file and reduce disk I/O.
```bash
echo "vm.swappiness = 1" | sudo tee /etc/sysctl.d/90-swappiness.conf

sudo sysctl --system
```

## tmpfs
Utilize a memory backed filesystem for /tmp to reduce writes

```
# /etc/fstab
...
tmpfs /tmp tmpfs defaults,nosuid,size=256m 0 0
...
```