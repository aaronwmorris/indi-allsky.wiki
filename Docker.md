# Indi Allsky Docker support

## docker compose v2
Please ensure you have the latest docker packages installed from the Docker site.  The docker build for indi-allsky requires docker compose v2.

Do **NOT** use the `docker-compose` syntax (with the dash) which implies docker compose v1.  Docker compose v2 uses `docker compose`.


### Platforms
* x86_64
    * Linux
    * Windows
    * Mac
* arm64
    * Linux
    * Mac - Apple Silicon (Mac M1+)


## Host setup

### INDI
In most cases, INDI (core and 3rd-party) will probably have to be installed on the host running the indiserver container.  The indiserver does **not** need to run on the host, but the host needs to create the device nodes and load the firmware so the indiserver container may connect to the devices.  With privileged containers, only the devices that exist when the container is started are created within the container.

### libcamera
The capture container needs to be `privileged` to permit access to the camera device for libcamera.  A `udev` related folder needs to be mapped to the container, too.  These settings are available, but commented out, in the docker-compose.yaml.


## Setup
Use the `setup_env.sh` script to setup your .env environment file and ssl certificates

```
./setup_env.sh
```

### Example .env
* Note: in July 2023, I renamed several variables starting with `INDI_ALLSKY_` to `INDIALLSKY_` for consistency.

```
INDIALLSKY_INDI_CCD_DRIVER=indi_simulator_ccd
INDIALLSKY_INDI_GPS_DRIVER=

INDIALLSKY_TIMEZONE=America/New_York

# This folder needs to be shared to the capture, gunicorn, and webserver containers
INDIALLSKY_IMAGE_FOLDER=/var/www/html/allsky/images

# Set to "true" (without quotes) to take dark frames instead of normal image capture
INDIALLSKY_DARK_CAPTURE_ENABLE=false
INDIALLSKY_DARK_CAPTURE_MODE=sigmaclip
INDIALLSKY_DARK_CAPTURE_BITMAX=16
INDIALLSKY_DARK_CAPTURE_DAYTIME=--daytime

# Folder for temporary files in capture process.  Uncomment to activate
#CAPTURE_TMPDIR=/tmp

INDIALLSKY_FLASK_AUTH_ALL_VIEWS=false
INDIALLSKY_FLASK_SECRET_KEY=0000000000000000000000000000000000000000000000000000000000000000
INDIALLSKY_FLASK_PASSWORD_KEY=00000000000000000000000000000000000000000000

INDIALLSKY_WEB_USER=username
INDIALLSKY_WEB_PASS=password
INDIALLSKY_WEB_NAME=First Last
INDIALLSKY_WEB_EMAIL=foobar@example.com

INDIALLSKY_MOSQUITTO_USER=username
INDIALLSKY_MOSQUITTO_PASS=password

# Set to "true" (without quotes) to generate a users API key
# remember to set back to "false" after first run
INDIALLSKY_WEB_GENERATE_APIKEY=false

# Only used on the debian build
INDIALLSKY_INDI_VERSION=v2.0.3
INDIALLSKY_LIBCAMERA_TAG=HEAD
INDIALLSKY_RPICAM_APPS_TAG=HEAD

INDIALLSKY_MARIADB_HOST=mariadb.indi.allsky
INDIALLSKY_MARIADB_PORT=3306
INDIALLSKY_MARIADB_SSL=false
INDIALLSKY_MARIADB_CHARSET=utf8mb4
INDIALLSKY_MARIADB_COLLATION=utf8mb4_unicode_ci

MARIADB_RANDOM_ROOT_PASSWORD=yes
MARIADB_DATABASE=indi_allsky
MARIADB_USER=indi_allsky_own
MARIADB_PASSWORD=randomlygeneratedpassword
```

### Update camera driver
If you have a ZWO camera, change the driver to the following
```
INDIALLSKY_INDI_CCD_DRIVER=indi_asi_ccd
```


### Build containers
```
docker compose build
```

If you experience dependency problems with the build, it may be necessary to manually build the base image first.
```
docker compose build indi.base
```


### Run containers
```
docker compose up

or

docker compose up --detach
```
Notes
* There are delays up to 120s for services to completely start
* Your camera must be plugged in prior to starting the indiserver_indi_allsky container

### Stop containers
```
docker compose down
```


## Info

The docker compose setup sets up a single container per process.


### Containers

* indiserver.indi.allsky
    * privileged container
* capture.indi.allsky
    * capture process
* gunicorn.indi.allsky
    * python application server
    * Flask database migrations managed here
* webserver.indi.allsky
    * reverse proxy
* mariadb.indi.allsky
    * MariaDB database
* mosquitto.indi.allsky
    * Mosquitto MQTT broker
* indi.base
    * intermediate image
    * does not run
* indi.allsky.base
    * intermediate image
    * does not run


### Exposed Ports

* webserver
    * 8080:80
    * 8443:443
* indiserver
    * 17624:7624
* gunicorn
    * 8000:8000 (commented out)
* mariadb
    * 13306:3306 (commented out)
* mosqutto
    * 18883:8883
    * 18081:8081


### Volumes

* images_indi_allsky
* migrations_indi_allsky (flask)
* database_indi_allsky (MariaDB)
* mosquitto_indi_allsky (Mosquitto)


## Updating indi-allsky
1. Navigate to the current git clone

        cd indi-allsky

1. Pull the latest changes via git

        git pull origin main

1. Rebuild containers
   * capture.indi.allsky
   * gunicorn.indi.allsky
   * webserver.indi.allsky

            docker compose build capture.indi.allsky gunicorn.indi.allsky webserver.indi.allsky


## Special scenarios


### Start only web interface

        docker compose up mariadb.indi.allsky gunicorn.indi.allsky webserver.indi.allsky

## Docker maintenance
Periodically, you may want to clean up artifacts left over by the docker build process.  These commands should not result in any data loss.

* Prune images
    * `docker image prune`
* Prune volumes
    * `docker volume prune`
* Prune full system
    * `docker system prune`
    * WARNING:  This will delete the intermediate build layers which may trigger a full rebuild if you need to update an image (for a code deploy).

## Run commands in container
You can run some of the command line scripts in the container using the following pattern.  Find the capture container ID by running `docker ps | grep capture.indi.allsky`

### User management
```bash
docker exec -it 012345678901 /home/allsky/venv/bin/python3 /home/allsky/indi-allsky/misc/usertool.py adduser

docker exec -it 012345678901 /home/allsky/venv/bin/python3 /home/allsky/indi-allsky/misc/usertool.py setadmin
```

#### Generate API key
```bash
docker exec -it 012345678901 /home/allsky/venv/bin/python3 /home/allsky/indi-allsky/misc/usertool.py genapikey
```


### Home Assistant Auto-Discovery
```bash
docker exec -it 012345678901 /home/allsky/venv/bin/python3 /home/allsky/indi-allsky/misc/home_assistant_auto_discovery.py
```

### Setup D-Bus connection to read time
```bash
# Create matching user account for allsky
sudo useradd -u 10001 -s /bin/false -M -l allsky-container

# Create dbus policy file
sudo tee /etc/dbus-1/system.d/allsky-timedate-policy.conf << 'EOF'
<!DOCTYPE busconfig PUBLIC
 "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
 "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
  <policy user="allsky-container">
    <allow send_destination="org.freedesktop.timedate1"/>
    <allow receive_sender="org.freedesktop.timedate1"/>
    <allow send_destination="org.freedesktop.timedate1"
           send_interface="org.freedesktop.DBus.Properties"/>
    <allow send_destination="org.freedesktop.timedate1"
           send_interface="org.freedesktop.timedate1"/>
  </policy>
</busconfig>
EOF

# Reload dbus configuration
sudo systemctl reload dbus
```

#### Docker compose change

Add to [docker-compose.yaml]
```yaml
services:
  gunicorn.indi.allsky:
    volumes:
      - /var/run/dbus/system_bus_socket:/var/run/dbus/system_bus_socket:ro
```

## Frequently Asked Questions
<details>
  <summary>Why compile INDI from source and not use the PPA?</summary>

***
The Ubuntu [INDI PPA](https://launchpad.net/~mutlaqja/+archive/ubuntu/ppa) is a convenient place to install INDI, however, there have been many instances of package dependency errors or broken functionality.  There is no way to install older packages from the PPA, therefore the only way to have enough control to ensure the system works is to compile from source.

Compiling from source also gives you the opportunity to install older versions or install from HEAD if something needs to be tested.  The git tag for the source code may be changed in your `.env`
***
</details>

<details>
  <summary>Why use Debian instead of Ubuntu?</summary>

***
This is somewhat a personal choice, but I feel Debian is a better choice for the foundation of Open Source Projects.  If Debian has problems for any reason in the future, I will gladly switch to a different base image for the containers.

* https://www.debian.org/intro/about
* https://www.debian.org/social_contract
***
</details>