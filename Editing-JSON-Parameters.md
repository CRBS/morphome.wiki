This page describes, in depth, how to employ custom settings to the morphome analysis pipeline by creating a custom JSON file in a format recognized by morphome.

The custom JSON file must be in the same format as the defaults.json file contained within the morphome package at: morphome/json/defaults.json. Therefore, it is typically good practice to just copy this file to another location and edit the copy.

Links for quick navigation:  

* [Overview of the JSON File Structure](#overview-of-the-json-file-structure)
* [Surface Parameters](#surface-parameters)
* [Skeleton Parameters](#skeleton-parameters)
* [Animation Parameters](#animation-parameters)

***


## Overview of the JSON File Structure  

    {
        "mitochondrion": {

            "surface_red": 0,
            "surface_green": 1,
            "surface_blue": 0,
            "surface_triangle_multiplier": 1,
            "surface_smooth_iterations": 10, 
            "surface_smooth_lambda": 0.6,

            "skeleton_width": 3,
            "skeleton_smooth_coefficient1": 0.7,
            "skeleton_smooth_coefficient2": 0.2,
            "skeleton_smooth_iterations": 10, 

            "node_red": 1,
            "node_green": 0,
            "node_blue": 0,  

            "write_animation": 0
        },
     ...
    }  


## Surface Parameters  

* **surface_red** - Red value of the color of the surface displayed, ranging from 0 to 1. NOTE: These and all other color values are only relevant if write_animation is set to 1 for the given organelle.
* **surface_green** - Green value of the color of the surface displayed, ranging from 0 to 1.
* **surface_blue** - Blue value of the color of the surface displayed, ranging from 0 to 1.
* **surface_triangle_multiplier** - 

![](https://googledrive.com/host/0B5cNal5REZCfLThpQVlHOEQ1bXM/surface_triangle_multiplier.jpg)

* **surface_smooth_iterations** -
* **surface_smooth_lambda** - 

![](https://googledrive.com/host/0B5cNal5REZCfLThpQVlHOEQ1bXM/surface_smooth.jpg)

## Skeleton Parameters  

* **skeleton_width** -
* **skeleton_smooth_coefficient1** -
* **skeleton_smooth_coefficient2** -
* **skeleton_smooth_iterations** -

![](https://googledrive.com/host/0B5cNal5REZCfLThpQVlHOEQ1bXM/skeleton_smooth.jpg)

* **node_red** - Red value of skeleton nodes, ranging from 0 to 1.
* **node_green** - Green value of skeleton nodes, ranging from 0 to 1.
* **node_blue** - Blue value of skeleton nodes, ranging from 0 to 1.

## Animation Parameters  

* **write_animation** -