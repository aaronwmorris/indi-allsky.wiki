# General

The default credentials for the web interface are
* User: `admin`
* Password: `secret`

## Change password
The web interface password may be changed with the following commands:
```
htpasswd /etc/indi-allsky/apache.passwd admin
```

## New Users
New users may be added with the following commands:
```
htpasswd /etc/indi-allsky/apache.passwd username
```

## Delete Uses
```
htpasswd -D /etc/indi-allsky/apache.passwd username
```