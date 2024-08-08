indi-allsky already makes extensive use of database indexes for peformance, but even those sometimes have limits.


The following indexes will turbo charge your image viewer experience!

# SQLite
```
sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite 'CREATE INDEX idx_image_createDate_YmdH on image (CAST(STRFTIME("%Y", "createDate") AS INTEGER), CAST(STRFTIME("%m", "createDate") AS INTEGER), CAST(STRFTIME("%d", "createDate") AS INTEGER), CAST(STRFTIME("%H", "createDate") AS INTEGER));'

sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite 'CREATE INDEX idx_video_dayDate_Ym on video (CAST(STRFTIME("%Y", "dayDate") AS INTEGER), CAST(STRFTIME("%m", "dayDate") AS INTEGER));'

sqlite3 /var/lib/indi-allsky/indi-allsky.sqlite 'CREATE INDEX idx_mini_video_dayDate_Ym on mini_video (CAST(STRFTIME("%Y", "dayDate") AS INTEGER), CAST(STRFTIME("%m", "dayDate") AS INTEGER));'

```

# MariaDB
MariaDB does not appear to support functional indexes

Testing this
```
ALTER TABLE image ADD createDate_year INT GENERATED ALWAYS AS (YEAR(createDate)) STORED;
ALTER TABLE image ADD createDate_month INT GENERATED ALWAYS AS (MONTH(createDate)) STORED;
ALTER TABLE image ADD createDate_day INT GENERATED ALWAYS AS (DAY(createDate)) STORED;
ALTER TABLE image ADD createDate_hour INT GENERATED ALWAYS AS (HOUR(createDate)) STORED;

CREATE INDEX idx_image_createDate_Ymdh on image(
 createDate_year,
 createDate_month,
 createDate_day,
 createDate_hour
);


ALTER TABLE video ADD dayDate_year INT GENERATED ALWAYS AS (YEAR(dayDate)) STORED;
ALTER TABLE video ADD dayDate_month INT GENERATED ALWAYS AS (MONTH(dayDate)) STORED;

CREATE INDEX idx_video_dayDate_Ym on video(
 dayDate_year,
 dayDate_month
);
```

# MySQL
tbd