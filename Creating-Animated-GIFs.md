[gifsicle]: http://www.lcdf.org/gifsicle/

Let's assume morphome has been run for an input IMOD file, mitochondrion.mod, which contains a single mitochondrion object. Also, assume the user used a custom JSON file, mito_anim.json, which has write_anim set to 1 for mitochondria:

    morphome/scripts/run_morphome.py --json mito_anim.json mitochondrion.mod /home/user/output

First, change into the output directory for the mitochondrion object. In this case, this would be:

    cd /home/user/output/mitochondrion.mod/obj_0001_mitochondrion

Once in this directory, you should notice a set of 18 mov.####.tif files, which correspond to images of the output rendering produced by Amira.

Assuming Image Magick is installed, next convert these TIF images into GIF image files in a batch process:

    for file in mov*.tif; do convert $file ${file%.tif}.gif; done

Next, these individual files can be appended to a final animation. One possible software available to do this is [Gifsicle][gifsicle]; the rest of this tutorial will assume the use of Gifsicle.

To create a final animated GIF using Gifsicle, try the following command:

    gifsicle --delay 25 --loop --colors 256 mov*.tif > anim.gif

This will produce a color, animated GIF with a delay between frames of 25/100 seconds that loops indefinitely. An example output is shown below:

![](https://googledrive.com/host/0B5cNal5REZCfLThpQVlHOEQ1bXM/mito_anim_1.gif)