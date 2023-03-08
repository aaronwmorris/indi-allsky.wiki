# General
indi-allsky provides a new web service API to synchronize images and videos to a remote indi-allsky [web] server.  indi-allsky is now capable of being its own remote web server instance.

# Generate API key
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

# Setup syncapi in indi-allsky local instance
Navigate to the config URL and enable the SyncAPI and add the following details.

* Remote base URL
* Username
* API key

Save and restart
