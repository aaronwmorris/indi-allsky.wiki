# Overview
indi-allsky supports several views to redirect requests to the latest images or videos.  This is achieved by returning a 302 redirect to the asset.  These views allow you to integrate the latest image into another web site.

## Direct file redirects
These redirect directly to the image or video file

### Latest Image
Redirects to latest image file
* https://hostname.local/indi-allsky/latestimage
    * Optional Parameters
        * `camera_id` - Camera ID

### Latest Timelapse Video
Redirects to latest timelapse video
* https://hostname.local/indi-allsky/latesttimelapse
    * Optional Parameters
        * `camera_id` - Camera ID
        * `night` - 0 for day, 1 for night

### Latest Startrail Timelapse Video
Redirects to latest startrail timelapse video
* https://hostname.local/indi-allsky/lateststartrail
    * Optional Parameters
        * `camera_id` - Camera ID

## View redirects
These redirect to the templated view to for the media
### Latest Image view
* https://hostname.local/indi-allsky/latestimageview
    * Optional Parameters
        * `camera_id` - Camera ID

### Latest Timelapse view
* https://hostname.local/indi-allsky/latesttimelapsewatch
    * Optional Parameters
        * `camera_id` - Camera ID
        * `night` - 0 for day, 1 for night

### Latest Startrail view
* https://hostname.local/indi-allsky/lateststartrailwatch
    * Optional Parameters
        * `camera_id` - Camera ID
