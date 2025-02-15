## Disable HTTP redirect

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
