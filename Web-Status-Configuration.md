# Overview
The Web Status section can be customized using a template and python string format codes.

Information regarding python string formats may be found here:
https://docs.python.org/3/library/string.html#formatspec

Each line of the template is wrapped in `<div></div>` tags and will be rendered as HTML.  HTML tags are allowed in the template.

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
| status         | str          |            | Status of indi-allsky |
| latitude       | float        |            | Latitude |
| longitude      | float        |            | Longitude |
| elevation      | int          |            |      |
| sidereal_time  | str          |            |      |
| mode           | str          |            |      |
| sun_alt        | float        |            |      |
| sun_dir        | str          |            |      |
| moon_alt       | float        |            |      |
| moon_dir       | str          |            |      |
| moon_phase_str | str          |            |      |
| moon_phase_sign| str          |            |      |
| moon_phase     | float        |            |      |
| moon_cycle_percent | float    |            |      |
| smoke_rating   | str          |            |      |
| smoke_rating_status | str     |            |      |
| kpindex        | float        |            |      |
| kpindex_rating | str          |            |      |
| kpindex_trend  | str          |            |      |
| kpindex_status | str          |            |      |
| ovation_max    | int          |            |      |
| ovation_max_status | str      |            |      |
| owner          | str          |            |      |
| location       | str          |            |      |
| lens_name      | str          |            |      |
| alt            | float        |            |      |
| az             | float        |            |      |
| camera_name    | str          |            |      |
| camera_friendly_name | str    |            |      |