## Disable HTTP redirect
indi-allsky runs in HTTPS-only mode by default.  Any requests to HTTP are automatically redirect to HTTPS.  You may use the following instructions to disable the HTTPS requirement.

After making these changes, it will be necessary to flush the cache in your browser to remove the HTTP Strict Transport Security [HSTS] settings.

### Apache
* File:  `/etc/apache2/sites-enabled/indi-allsky.conf`
* Comment out the `RewriteCond` and `RewriteRule` to prevent the HTTPS redirect

        # HTTP vhost
        <VirtualHost *:80>
            RewriteEngine On
        
            ### Comment this section to permit HTTP access to indi-allsky
            ###  SESSION_COOKIE_SECURE will have to be set to "false" in flash config
            #RewriteCond "%{HTTPS}" off
            #RewriteRule "^/(.*)" "https://%{SERVER_NAME}:443/$1" [R,L]
            ###

* Comment out HSTS config

            ### 1 week HSTS header
            #Header always set Strict-Transport-Security "max-age=604800; includeSubDomains"

* Restart apache

        sudo systemctl restart apache2

## Disable secure cookies
* File:  `/etc/indi-allsky/flask.json`

          "SESSION_COOKIE_SECURE": false,
          ...
          "REMEMBER_COOKIE_SECURE": false,

* Restart flask

        systemctl --user restart gunicorn-indi-allsky