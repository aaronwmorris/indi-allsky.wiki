# General

Contents of the misc/ folder in indi-allsky

| Script                   | Description |
| ------------------------ | ----------- |
| adsb\_test.py             | Test ADS-B aircraft tracking config |
| aurora\_cron.py           | Updates aurora and smoke data for remote installs of indi-allsky |
| build\_indi.sh            | Downloads and compiles indi and indi-3rdparty |
| build\_libcamera.sh       | Downloads and compiles libcamera and rpicam utils |
| camera\_change.sh         | Reconfigures indiserver for new camera without having to run full setup.sh |
| camera\_properties.py     | Dumps the camera properties and names |
| convert\_db.py            | Migrates data from SQLite to MySQL database |
| create\_thumbnails.py     | Generates thumbnails for images created before the thumbnail code was implemented |
| example\_ccd\_temp.py      | Example script for external CCD temperature data |
| example\_ccd\_temp.sh      | Example script for external CCD temperature data |
| expire\_images.py         | Manual image and video expiration |
| flush\_images.py          | Delete all images and (optionally) videos |
| home\_assistant\_auto\_discovery.py | Creates Home Assistant Auto-Discovery topics for indi-allsky |
| import\_darks\_frames.py   | Imports existing dark frames into database |
| libcamera\_enable\_dpc.sh  | Re-enables Defective Pixel Correction for libcamera |
| mysql\_optimize.sh        | Runs optimize against indi-allsky mysql tables |
| oci\_config\_test.py       | Oracle Cloud test script |
| populate\_data.py         | Populates data for older images that is now automatically generated |
| rebuild\_pyindi-client.sh | Re-builds pyindi-client, ignoring cached wheels |
| sensor\_test.py           | Test hardware sensor configuration |
| setup\_gpsd.sh            | Install and basic setup for gpsd |
| setup\_hotspot.sh         | Setup basic WIFI hotspot using NetworkManager |
| setup\_mosquitto.sh       | Install and basic etup for mosquitto MQTT broker |
| setup\_rtc\_i2c.sh         | Setup of I2C real-time clock module |
| setup\_usb\_automount.sh   | Setup of udisk2 automount for USB devices |
| support\_info.sh          | Generate Support Info |
| upload\_sync.py           | Script to retry failed uploads |
| usertool.py              | CLI user management tool for indi-allsky |
| validate\_db\_entries.py   | Validates image and video files referenced in the database |
| web\_only\_setup.sh        | Simplified setup.sh replacement for web-only installs of indi-allsky |
