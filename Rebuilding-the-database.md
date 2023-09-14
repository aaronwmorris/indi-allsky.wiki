# General

## Integrity Check
If the database has become corrupted, try to run an integrity check.  A common error for a corrupted database is `sqlite3.DatabaseError: database disk image is malformed`

```
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite "PRAGMA integrity_check;"
```

## Rebuild
If the sqlite database becomes corrupted or you move the files to a new device, you can easily rebuild the sqlite DB.

The import process will try to reimport all images, dark frames, timelapse videos, and keograms.

1. Stop services

        systemctl --user stop indi-allsky
        systemctl --user stop gunicorn-indi-allsky

1. Delete the old sqlite DB

        rm -f /var/lib/indi-allsky/indi-allsky.sqlite*

1. Remove the previous alembic migrations

        rm -f /var/lib/indi-allsky/migrations/versions/*.py

1. Recreate the DB with alembic

        flask db revision --autogenerate
        flask db upgrade head

1. Bootstrap the config in the DB

        ./config.py bootstrap

1. Import data.  This can run concurrently with indi-allsky

        ./allsky.py dbImportImages

With a full 30 days of files, it can take about one hour to fully rebuild the database on Raspberry Pi 3 hardware.

