## journald
systemd journald logging contributes to a significant amount of disk I/O.  Changing the storage to `volatile` only logs to memory

```
[Journal]
Storage=volatile
Compress=yes
RateLimitIntervalSec=30s
RateLimitBurst=10000
SystemMaxUse=20M
```