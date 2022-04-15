# General

If you update indi-allsky, it may be necessary to upgrade the sqlite database schema.  The python library [Alembic](https://alembic.sqlalchemy.org/) is used to manage the database models in code.

1. Activate python virtual environment
```
source virtualenv/indi-allsky/bin/activate
```
1. [Backup](#backups) the database
1. Run the database migration.
```
flask db revision --autogenerate
flask db upgrade head
```

# Backups
The sqlite database is located at `/var/lib/indi-allsky/indi-allsky.sqlite`

```
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite .dump | gzip -c > /var/lib/indi-allsky/backup_$(date +%Y%m%d_%H%M%S).sql.gz
```

# Restore

1. Move the original DB
```
mv /var/lib/indi-allsky/indi-allsky.sqlite /var/lib/indi-allsky/indi-allsky.sqlite_$(date +%Y%m%d_%H%M%S)
```
1. Restore a backup
```
gunzip -c /var/lib/indi-allsky/backup_20211231_010101.sql.gz | sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite
```