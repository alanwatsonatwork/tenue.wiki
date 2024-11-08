# Basic Use

Here is an example of making a bias, darks, flat in r, and then stacking an image in r. We are using the `ogse` instrument.

      import tenue.instrument.ogse
      from tenue import *
      makebias("/nas/archive-colibri/raw/20241024/executor/images/2024B-0002/0/0/*.fz")
      makedark("/nas/archive-colibri/raw/20241104/executor/images/2024B-0003/0/0/*.fz", 5)
      makeflat("/nas/archive-colibri/raw/20241024/executor/images/2024B-0001/0/1/*.fz", "r")
      makedark("/nas/archive-colibri/raw/20241104/executor/images/2024B-0003/0/1/*.fz", 60)
      makeobject("/nas/archive-colibri/raw/20241031/executor/images/2024B-1000/20241030054756/0/*.fz", \
                     "grb", "r", triggertime="2024-10-30T05:48:03")

This will create the following files in the current directory:


      bias.fits
      dark-5.fits
      dark-60.fits
      flat-r.fits
      grb-r-sky.fits
      grb-r.fits

The `triggertime` argument is optional, but if it is given then `makeobject` will show the time between the first and last observation and the trigger.

The image will be aligned according to the telescope offsets given in the image headers. These are not completely accurate. Therefore, we do a second iteration aligning the images using an isolated star. Find the approximate coordinates (x,y) of an isolated star in the image show by `makeobject`. In this case, x = 700 and y = 1100 are suitable. Then run it again as follows:






      