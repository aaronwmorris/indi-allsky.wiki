# General
indi-allsky provides a new web service API to synchronize images and videos to a remote indi-allsky [web] server.  indi-allsky is now capable of being its own remote web server instance.

## Terms
* `local` - The server connected to the camera
* `remote` - The server receiving the uploaded files

## Install remote server
Install the indi-allsky web application on the remote server.  The server needs the ability to run a gunicorn service via systemd and a reverse proxy in Apache.  Nginx can be made to work, as well.

Once installed, you can disable the indiserver and indi-allsky timers.

```
systemctl --user disable indiserver.service
systemctl --user disable indi-allsky.timer
```

## Generate API key
On the remote indi-allsky server, after the web server is deployed, generate an API key for the remote user.  You may create a dedicated user account for the sync activity.

* Create user

        source virtualenv/indi-allsky/bin/activate
        
        $ ./misc/usertool.py adduser -u foobar123
        Password (not echoed):
        Password (again):
        Name: SyncAPI user
        Email: foo@example.com

* Set admin

        $ ./misc/usertool.py setadmin -u foobar123

* Generate API key

        $ ./misc/usertool.py genapikey -u foobar123

        API key: 00000000000000000000000000000000000000000000000000

## Setup syncapi
Navigate to the config URL in the local server and enable the SyncAPI and add the following details.

* Remote base URL
* Username
* API key

Save and restart

### Enable multiple upload workers (optional)
You may also enable multiple upload workers so that a single transfer does not halt all upload activities.  More workers requires more memory to support the additional processes.  2GB of memory is recommended for additional workers.

# API Overview

The SyncAPI is roughly idiomatic with a standard REST API, however there are some deviations.

Images and videos have two components that are required for uploads:
1. Metadata (create date, exposure, gain, etc)
1. The file itself

Normally, in a REST service, data is added using a JSON request, however in order to minimize the number of calls required to upload a file, the POST, PUT, and DELETE methods are implemented as a `multipart/form-data` form upload.  The metadata and media file are uploaded as two separate file objects and processed in the same request.

## Endpoints:
| Type             | Endpoint                | Note |
| ---------------- | ----------------------- | ---- |
| CAMERA           | sync/v1/camera          |      |
| IMAGE            | sync/v1/image           |      |
| VIDEO            | sync/v1/video           |      |
| KEOGRAM          | sync/v1/keogram         |      |
| STARTRAIL        | sync/v1/startrail       |      |
| STARTRAIL_VIDEO  | sync/v1/startrailvideo  |      |
| PANORAMA_IMAGE   | sync/v1/panoramaimage   |      |
| PANORAMA_VIDEO   | sync/v1/panoramavideo   |      |
| THUMBNAIL        | sync/v1/thumbnail       |      |
| RAW_IMAGE        | sync/v1/rawimage        | not currently used |
| FITS_IMAGE       | sync/v1/fitsimage       | not currently used |

## Methods
* GET - returns file ID and URI
* POST - upload and add file (will not overwrite existing file)
* PUT - upload and add/overwrite file
* DELETE - delete file

