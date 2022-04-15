# General
Start a sqlite session with the following command
```
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite
```

## Queries

* Show number of seconds between each image and the last image for the last 24 hours.

        SELECT
          id,
          createDate,
          ROUND(exposure, 1),
          strftime('%s', createDate) - LAG(strftime('%s', createDate))
            OVER (ORDER BY createDate) AS date_diff
        FROM image
        WHERE
          createDate > datetime(datetime('now'), '-24 HOUR')
        ORDER BY
          createDate DESC;


* Show SQM values and relative increase from last SQM value for the last hour.

        SELECT
          id,
          createDate,
          CAST(sqm AS int),
          CAST((sqm - LAG(sqm) OVER (ORDER BY createDate)) AS int)
        FROM image
        WHERE
          createDate > datetime(datetime('now'), '-1 HOUR')
        ORDER BY createDate DESC;