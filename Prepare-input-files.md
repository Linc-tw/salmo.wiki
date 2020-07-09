Here are the input files required for running _Salmo_:
- _Flask_ maps
- Masks
- Redshift distributions

## How to generate _Flask_ maps?

Well, just need to download it from [here](https://github.com/hsxavier/flask) and run it. The code is very user-friendly but there are still some caveats.

There exist 2 approaches to generate _Flask_ maps: (1) joint C_ell approach (default) and (2) line-of-sight (LOS) approach. 

### Joint C_ell approach

To run this, one needs to provide joint C_ell between matter distributions and lensing signals. There is a risk to encounter C_ell regularization during the lognormal transformations.

Interpreted as at the center of z bins

### Line-of-sight approach

Interpreted as at the upper boundaries of z bins



### If not generated from _Flask_

FITS file

density map & lensing map

first 3 extensions

sign convention



## How to generate masks?

FITS file

1st extension

HEALPix

nside, ring ordering

type mask or ratio mask

## How to generate redshift distributions?

ASCII file

histogram format

equal binning

