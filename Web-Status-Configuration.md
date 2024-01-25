# Overview
The Web Status section can be customized using a template and python string format codes.

Information regarding python string formats may be found here:
https://docs.python.org/3/library/string.html#formatspec

## Defaults
This is the default template
```
Status: {status:s}
Lat: {latitude:0.1f}/Long: {longitude:0.1f}
Sidereal: {sidereal_time:s}
Mode: {mode:s}
Sun: {sun_alt:0.1f}&deg; {sun_dir:s}
Moon: {moon_alt:0.1f}&deg; {moon_dir:s}
Phase: {moon_phase_str:s} <span data-bs-toggle="tooltip" data-bs-placement="right" title="{moon_phase:0.0f}%">{moon_phase_sign:s}</span>
Smoke: {smoke_rating:s} {smoke_rating_status}
Kp-index: {kpindex:0.2f} {kpindex_rating:s} {kpindex_trend:s} {kpindex_status:s}
Aurora: {ovation_max:d}% {ovation_max_status}
```

## Variables

| Name           | Type         | Add Date   | Info |
| -------------- | ------------ | ---------- | ---- |
| status         |              |            |      |
| latitude       |              |            |      |
| longitude      |              |            |      |
| elevation      |              |            |      |
| sidereal_time  |              |            |      |
| mode           |              |            |      |
| sun_alt        |              |            |      |
| sun_dir        |              |            |      |
| moon_alt       |              |            |      |
| moon_dir       |              |            |      |
| moon_phase_str |              |            |      |
| moon_phase_sign|              |            |      |
| moon_phase     |              |            |      |
| moon_cycle_percent |          |            |      |
| smoke_rating   |              |            |      |
| smoke_rating_status |         |            |      |
| kpindex        |              |            |      |
| kpindex_rating |              |            |      |
| kpindex_trend  |              |            |      |
| kpindex_status |              |            |      |
| ovation_max    |              |            |      |
| ovation_max_status |          |            |      |
| owner          |              |            |      |
| location       |              |            |      |
| lens_name      |              |            |      |
| alt            |              |            |      |
| az             |              |            |      |
| camera_name    |              |            |      |
| camera_friendly_name |        |            |      |