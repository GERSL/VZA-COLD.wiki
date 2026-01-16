![alt](https://github.com/GERSL/VZA-COLD/blob/main/figure/gee_app.png)

# Global Artificial Light at Night (ALAN) Change Monitoring App (2014–2022)

This [Google Earth Engine (GEE) App](https://ee-downloading.projects.earthengine.app/view/alan-change) provides a global visualization of changes in artificial nighttime light from 2014 to 2022, covering terrestrial areas between 70° N and 60° S. The results were derived from NASA's daily Black Marble atmospheric- and lunar-BRDF-corrected Day/Night Band (DNB) observations. The tool allows users to explore both abrupt and gradual changes in nighttime brightness at the pixel scale.

## Overview

The app displays:

* A global interactive map showing ALAN change intensities.
* Controls for selecting the time window and change type.
* A swipe tool (in the middle of the map window) that enables side-by-side comparison of abrupt (left) vs. gradual (right) change maps.

The map shows the ALAN change intensity in nW·cm⁻²·sr⁻¹:
* Increased (red)
* Decreased (blue)
* Remained stable (near neutral colors or white)

## Interface Guide
### 1. Map Viewer

Pan and zoom to explore global patterns. Colored pixels represent the intensity and direction of ALAN change.

### 2. Time Selector
You can select a specific year to view a single-year change map or choose the full 2014–2022 period to view the accumulated change maps that present the cumulative sum of change intensities over the nine years.

### 3. Background Map
You can choose the background from either high-resolution satellite imagery (default) or a black background.

### 4. Location Search
You can type in geographic latitude/longitude or an address to fly to a specific location.