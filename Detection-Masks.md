# Overview

The default detection mechanism in indi-allsky selects a rectangular region in an image to perform star and meteor detection.  This works well when you have an unobstructed view, but this is not always the case.

Masks allow you to more specifically crop areas of an image.

## Default Region of Interest
Using the following image as an example.
![unmasked_example](https://user-images.githubusercontent.com/17464290/179873935-0d82df86-48a7-4ded-ba15-0eb2709a52b3.jpg)

The default RoI for this image look like this.  The central region is automatically calculated based on the dimensions of the image.
![default_roi](https://user-images.githubusercontent.com/17464290/179874008-f92a48c1-5c3d-4e33-a267-6ecfef545a17.jpg)

