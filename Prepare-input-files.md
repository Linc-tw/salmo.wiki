Here are the input files required for running _Salmo_:
- density and lensing maps
- masks
- redshift distributions

Users can find example files in `demo/input`.

## How to generate density and lensing maps?

The easiest way is to use [_Flask_](https://github.com/hsxavier/flask). The code is very user-friendly.

### Choose wisely how to generate maps

There exist 2 approaches to generate _Flask_ maps: (1) joint _C\_ell_ approach and (2) line-of-sight (LOS) approach. The first approach is _Flask_'s default in the demo. However, it can encounter the _C\_ell_ regularization problem and fail to generate maps. This problem often occurs when _ell_ is high. Please read _Flask_'s documentation for details.

To successfully run _Flask_ in the LOS approach, it is not enough to change `DENS2KAPPA` from `0` to `1` in _Flask_'s `.config`. Users have to change the `FIELDS_INFO` file as well. All rows of `field type = 2` should be removed. Otherwise, _Flask_ will still look for lensing _C\_ell_ and use the joint _C\_ell_ approach to create a set of lensing maps, before duplicating them with the LOS approach.

As far as _Salmo_ is concerned, users should use different `TASK` if the input _Flask_ maps are generated in different approaches. The reason is that in the joint _C\_ell_ approach, the lensing maps are interpreted as values **at the center** of redshift bins; while in the LOS approach, values are as if evaluated **at the upper edges** of redshift bins. Users should be careful about consistency.

### Deal with galaxy bias

If you assume a galaxy bias of 1 and the Poisson process for sampling, then you can directly sample galaxies from matter density maps of _Flask_. However, if the bias is different from 1, matter density maps and galaxy density maps do not coincide anymore. 

To account for galaxy bias in the joint _C\_ell_ approach, users need to provide galaxy-galaxy, galaxy-lensing, and lensing-lensing _C\_ell_ as inputs to generate maps.

In the LOS approach, users need to call _Flask_ twice. The first call creates galaxy density maps with galaxy _C\_ell_. The random seed has to be documented. In the second call, we use the same seed to create proper matter density maps with matter _C\_ell_. Then we generate lensing maps from LOS integrations. If the seed is the same, the galaxy and lensing maps thus obtained will be coherent.

If the galaxy bias is not 1 but a different constant, then only matter _C\_ell_ is required as we can use `SCALE_CLS` in _Flask_ to scale it. Still 2 _Flask_ calls: the first one with `SCALE_CLS` set to bias-squared, and the second one without scaling but with the same seed. This has been implemented in `demo/flask_salmo_wrapper.py`. Please see [Run demo scripts](https://github.com/Linc-tw/salmo/wiki/Run-demo-scripts) for details.

### If not generated from _Flask_

If you want to prepare density and lensing maps in your own ways, all maps should be stored as FITS files. Density maps have 1 extension and lensing maps have 3 (in the order of _kappa_, _gamma\_1_, and _gamma\_2_). All maps have to be ring-ordered HEALPix maps. Each extension must be a binary table of one single column of type `1024E`, which means that each element of the column is actually a single-floating-number array of 1024 values. Therefore, the number of rows is exactly _12*N\_side^2/1024_, such that the fully extracted column is actually a `float` matrix. By flattening it, one obtains a ring-ordered HEALPix map of which the indices are implicit.

If you prepare lensing maps yourself, be careful about the sign of _gamma_. If you know the paper of [Hu (2000)](https://arxiv.org/abs/astro-ph/0001303), the minus sign at the first line of Eq. (A10) is missing. This implies that a minus sign has been added to **both** _gamma\_1_ **and** _gamma\_2_ when doing kappa-to-gamma transformation. 

If you do not understand what the above means, flip the sign of _gamma\_1_ and run a test. If the result does not make sense, flip the sign of _gamma\_2_ and try again. One of these two should work. 


## What's the format for mask files?

Masks are also HEALPix maps. They don't necessarily have to be binary. If not binary, the value of each pixel is interpreted as **ratio of the local density to the mean density**. This implies that if the underlying matter density is the same, then on average one would expect 3 times more galaxies in a pixel of `1.5` than another of `0.5`. This can be used to elegantly account for some spatial variability of your survey. 

If you choose to generate non-binary masks, beware that the effective survey area will be decided by the sum of mask values following: _A\_survey = A_pix * (sum\_i mask\_i)_, since the expected total number of galaxies can be obtained by multiplying both sides by _n\_gal_. In the limit of binary masks, _sum\_i mask\_i_ is just the number of activated pixels. We fall back trivially to _A\_survey = A_pix * N\_pix_.

Masks are loaded by _Salmo_ as FITS files. The detailed format is the same as the density map. See the first paragraph of "If not generated from _Flask_" for details.

## What's the format for redshift distribution files?

Redshift distributions are loaded by _Salmo_ as ASCII files. Each of them is a "histogram" so has 2 columns. Columns are separated by space. Any line started with `#` is ignored.

The first column stands for the lower edge of the redshift  bins. The second one is the histogram counts. The last value of the second column is conventionally ignored. Do **not** use unequal binning as the codes will not interpret it correctly. The histogram does not need to be normalized. Only the relative values matter.


