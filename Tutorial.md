# Basic Use

## Importing Tenue and Selecting the Instrument

Import Tenue and indicate that we using the `ogse` instrument:

      from tenue import *
      import tenue.instrument.ogse

## Making and Using Biases, Darks, and Flats

Now lets make a bias, darks, flat in r: 

      makebias("/nas/archive-colibri/raw/20241024/executor/images/2024B-0002/0/0/*.fz")
      makedark("/nas/archive-colibri/raw/20241104/executor/images/2024B-0003/0/0/*.fz", 5)
      makeflat("/nas/archive-colibri/raw/20241024/executor/images/2024B-0001/0/1/*.fz", "r")
      makedark("/nas/archive-colibri/raw/20241104/executor/images/2024B-0003/0/1/*.fz", 60)

This will create the following files in the current directory:

      bias.fits
      dark-5.fits
      dark-60.fits
      flat-r.fits

The flats are taken with an exposure of 5 seconds, so we create the appropriate dark before making the flat.

Tenue keeps the current bias, dark, and flat in memory and used them when it processes images. The `makebias`, `makedark`, and `makeflat` procedures both create these images and load them into memory. However, Tenue can also load them them from disk using:

      readbias()
      readdark(60)
      readflat(r)

These two can be combined by checking for the appropriate file. If it exists, it can be read. If not, it is made:

      from os.path import exists
      
      if exists("bias.fits"):
          readbias()
      else:
          %time makebias(rawdir + "20241105/executor/images/2024B-0002/0/0/*.fz")
      
      if exists("dark-5.fits"):
          readdark(5)
      else:
          %time makedark(rawdir + "20241105/executor/images/2024B-0003/0/0/*.fz", 5)
      
      if exists("flat-r.fits"):
          readflat("r")
      else:
          %time makeflat(rawdir + "20241105/executor/images/2024B-0001/0/1/*.fz", "r")
    
      if exists("dark-60.fits"):
          readdark(60)
      else:
          %time makedark(rawdir + "20241105/executor/images/2024B-0003/0/1/*.fz", 60)

## Stacking: First Iteration

To create an initial stack of object exposures, load the appropriate bias, dark, and flat, and then use:

      makeobject("/nas/archive-colibri/raw/20241031/executor/images/2024B-1000/20241030054756/0/*.fz", \
                     "grb", "r", triggertime="2024-10-30T05:48:03")

This will produce these files:

      grb-r-sky.fits
      grb-r.fits

The `triggertime` argument is optional, but if it is given then `makeobject` will show the time between the first and last observation and the trigger.

## Stacking: Second Iteration

The first image will be aligned according to the telescope offsets given in the image headers. These are not completely accurate. Therefore, we do a second iteration aligning the images using an isolated star. Find the approximate coordinates (x,y) of an isolated star in the image show by `makeobject`. In this case, x = 700 and y = 1100 are suitable. Then run it again as follows:

      makeobject("/nas/archive-colibri/raw/20241031/executor/images/2024B-1000/20241030054756/0/*.fz", \
                 "grb", "r", triggertime="2024-10-30T05:48:03",
                 xalign=700, yalign=1100)





      