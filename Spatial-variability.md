This page is dedicated to the last section of _Salmo_ `.par` file, namely "variable depth". You do not need to read this page to make _Salmo_ work. Only worry about this if you dream of generating fancy mocks.

## Context

Let's assume that for some reasons, some key properties of our survey have some spatial variability and you want to account for that in mocks. Let's say that you have already analyzed this variability and decided to split your galaxy samples into _N_ populations. Each has its own mask and redshift distribution.

To account for this scenario, the most intuitive way is to use `nbTypes`, `maskPath`, and `nOfZPath` to specify all sub-populations. Now the problem is, if you have _M_ tomographic bins and want to do the same for each bin, you will end up with _N*M_ types of galaxies. Due to speed and memories, _Salmo_ can become difficult to handle if _N*M_ is too large.

The solution to this is a mechanism to deal with spatial variability separately. The framework in which the author used this was for "variable depth" of the KiDS survey, where different pointings have different "observing depths". This introduces a spatial variation of galaxy number density and shape noise. 

In the following I will explain how to configure the variable depth section of _Salmo_ and show how this can be extended to other spatial selections.

## How to configure variable depth?

One thing to highlight before we start: the variable depth part can be used jointly with other parts of `.par`. This means that in one run, there can be some galaxy types generated from the normal settings and some others from the variable depth settings.

`doVariableDepth`: decide whether to account for variable depth or not
- `0`: nope
- `1`: apply the settings below

Now we have to specify the number of "depth maps". These are maps which contain reference values based on which galaxy density and shape noise are calculated. How exactly? Will explain later.

`nbDepthMaps`: number of depth maps
- This indicates how many files you want to generate per tomographic bin. 
- For example, if your survey has two patches (say North and South) and you want to separate them, put `2` here.

`depthMapPath`: path to the depth map for a given patch
- This variable has to be followed by an integer, then a string.
- `depthMapPath` is actually an array of string.
- The integer is the index, starting from `0` and should not exceed `nbDepthMaps-1`.
- The string is the path to the depth map and can be relative or absolute.
- All indices have to be specified.

Now we have to specify "depth bins".

`N_depth`: number of depth bins
- This decides how many populations in each tomographic bin you want to subdivide galaxies into. 
- This corresponds to "_N_" mentioned above.

`bin_depth`: bin edge values for depth bins
- This should have `N_depth+1` values.

Now we specify the number of tomographic bins and the relationship of the key quantities of each with regard to depth. The key quantities are galaxy number density (_n\_gal_) and shape noise (_sigma\_eps_). We assume that these quantities depend linearly on depth, as we found so in the KiDS survey. In this case, only slope and intercept are needed to characterize each quantity in each tomographic bin.

`nbTomo`: number of tomographic bins
- This corresponds to "_M_" mentioned above.

`a_n_gal`: slope parameters for _n\_gal_  
`b_n_gal`: intercept parameters for _n\_gal_  
`a_sigma_eps`: slope parameters for _sigma\_eps_  
`b_sigma_eps`: intercept parameters for _sigma\_eps_
- _n\_gal_ = `a_n_gal`*depth + `b_n_gal`
- _sigma\_eps_ = `a_sigma_eps`*depth + `b_sigma_eps`
- These variables are arrays of `float`.
- The array length has to be `nbTomo`.
- The _k_-th value is for the _k_-th tomographic bin.

Now let's define the final bit of this section. We need to provide a redshift distribution for each depth bin of each tomographic bin. That means, we need have _N*M_ inputs here.

`VD_nOfZPath`: path to variable depth _n(z)_ for a given depth bin and a tomographic bin
- This variable has to be followed by an integer, then a string.
- `VD_nOfZPath` is actually an array of string.
- The integer is the index, starting from `0` and should not exceed `N_depth*nbTomo-1`.
- The string is the path to the redshift histogram and can be relative or absolute.
- All indices have to be specified.
- The index of the depth bin varies first, which means that `VD_nOfZPath[1]` is the path for the 1st depth bin of the 0th tomographic bin, **not** the 0th depth bin of the 1st tomographic bin.

Let's summarize. Given a tomographic bin, _Salmo_ looks for the corresponding `a_n_gal`, `b_n_gal`, `a_sigma_eps`, and `b_sigma_eps` values. Given a depth map, _Salmo_ will check the depth value of each pixel. This value determines which depth bin the pixel corresponds to and allows to identify which redshift distribution to use. It also allows to calculate (thanks to `a_n_gal`, `b_n_gal`, `a_sigma_eps`, and `b_sigma_eps`) what the corresponding _n\_gal_ and _sigma\_eps_ values are. With the _n(z)_, _n\_gal_, and _sigma\_eps_, _Salmo_ generates galaxies for the given pixel. 

When the loops over pixels, depth maps, and tomographic bins are complete, we obtain a full-sky mock catalogue. If `outStyle=64`, then each tomographic bin of each depth map will be considered as a type. Although we explicitly define depth bins in the process, its impact on catalogues becomes implicit in the end.


## What about more general spatial variability?

You might have a survey which has a strong spatial selection effect. Its galaxy density depends on other stuffs, not depth (let's forget shape noise for the moment). The dependence is not even linear, but you still want to teach _Salmo_ to account for it. What to do? Is it possible?

Short answer: yes, it's possible.

The way to configure this is to prepare "depth maps" directly as galaxy density maps, then to set `a_n_gal=1` and `b_n_gal=0`. In this way, users only need to choose "depth bin" carefully, such that redshift distributions are properly assigned. That's it!

