# Design principles
I have tried to take security considerations as a first class design principle.  While there may be some compromises security-wise, I have tried to do the Right Thing© to minimize risks.

# General
* All software components run as a non-privileged (non-root) user.  Any user may be used--the pi user is not assumed.
    * indiserver
    * indi-allsky
    * flask
* The user used will be added as a member of the following groups for device access:
    * `video` - Access to web cameras
    * `dialout` - Access to serial ports

# Privileged Access
The indi-allsky OS user is assigned the following designated privileged actions:
* Shutdown/reboot system (via web inteface)
* Set system time (via web interface)
* Auto-mount USB sticks

All of these activities are performed via standard [SystemD](https://www.freedesktop.org/wiki/Software/systemd/) and [udisks](https://www.freedesktop.org/wiki/Software/udisks/) interfaces.  Privileges are assigned using standard [polkit](http://www.freedesktop.org/wiki/Software/polkit) definitions.


# Web Interface
The web interface is designed to run with a self-signed server certificate.  The certificate is generated on first run of setup.sh and is stored in with the system server certificates in `/usr/local/share/ca-certificates/` and added to the system trust store.
* 4096 bit key
* SHA512 hash
* SAN extension

[Flask](https://flask.palletsprojects.com/) is used as the application server layer.  CSRF tokens are used for all server interactions and should prevent most cross-site scripting attacks.
* [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery) tokens to prevent XSS attacks
* [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) to enforce HTTPS mode
* Session cookies are set with secure flag
* [SQLAlchemy](https://www.sqlalchemy.org/) ORM to prevent SQL injection attacks

Web authentication is currently provided by a simple realm based authentication (ie .htaccess) at the web server level.

# File transfers
indi-allsky supports several secure (and unsecure) file transfer protocols.  indi-allsky may bypass certificate and host key validations for convenience.

# Warnings
* Images and videos may be deleted from the web interface.  There are facilities to prevent accidental deletion, however there are no access controls to prevent access to these functions once a user is able to login.  All valid users have full privileges.
* indi-allsky uses various astronomy and image manipulation related python libraries.  Most of these libraries are community managed and may contain security vulnerabilities.