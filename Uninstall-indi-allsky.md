If you wish to remove or disable indi-allsky

# Disable services
Running the following commands is sufficient to stop the program from running, but it will remain installed.
```
systemctl --user disable indiserver
systemctl --user disable indi-allsky
```

# Folders
indi-allsky uses the following folders for operation
* `/etc/indi-allsky/` <- configuration, insignificant space usage
* `/var/log/indi-allsky/` <- logs
* `/var/www/html/allsky/` <- images and videos
* `/var/lib/indi-allsky/` <- database, insignificant space usage