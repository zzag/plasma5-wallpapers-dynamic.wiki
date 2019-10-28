# KPlugin

#### Id

The unique id of the dynamic wallpaper.

#### Name

The user visible name of the dynamic wallpaper, it will be displayed below the preview image.

# Wallpaper

#### Preview

The filename of the preview image. This key is optional.

#### Type

The type of the dynamic wallpaper. Possible values: solar and timed.

# Solar metadata

#### Azimuth

The azimuth angle of the Sun, in decimal degrees.

#### Elevation

The altitude of the Sun, in decimal degrees.

# Timed metadata

#### Time

A real number between 0 and 1, which is computed as follows

```
time = the number of seconds since the start of the day / 86400
```