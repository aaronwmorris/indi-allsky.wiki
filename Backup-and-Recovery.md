# Overview
Backup and recovery of indi-allsky involves backing up 4 areas
1. Database
1. Database migrations
1. Flask config
1. indi-allsky environment (optional)
1. Images and videos

## Database
### SQLite database
```
# Backup
sqlite3 "/var/lib/indi-allsky/indi-allsky.sqlite" .dump | gzip -c > "backup_indi-allsky_$(date +%Y%m%d_%H%M%S).sql.gz"

# Restore
gunzip -c backup_indi-allsky_00000000.sql.gz | sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite
```
Note: You can backup the binary sqlite database file itself, but it is **NOT** portable between platforms (ARM -> Intel)

## Database migrations
```
# Backup
tar -C /var/lib/indi-allsky/migrations --exclude="*.py[oc]" -cvf - . | gzip -c > "backup_indi-allsky_migrations_$(date +%Y%m%d_%H%M%S).tgz"

# Restore
tar -C /var/lib/indi-allsky/migrations -xvfz backup_indi-allsky_migrations_00000000.tgz
```

## Flask config
The flask config is at `/etc/flask.json`

## indi-allsky environment
Service environment variables are located at `/etc/indi-allsky/indi-allsky.env`.  This is an optional file.

## Images and vides
Images and videos are normally located at `/var/www/html/allsky/images/`