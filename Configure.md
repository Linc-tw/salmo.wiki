Most information already specified in the `.par` file.

## `.par` file convention

- All contents after the first `#` of each line are ignored.
- Spaces, tabs, `,`, and `=` are considered as delimiters.
- The maximum number of characters per line is 1023.
- Changing lines by `\` is **not** supported.
- Unknown keys will be warned.
- Missing keys will **not** be warned.


## 1. Generality

`seed`: seed for random number generator
- Take an integer or any string containing "r".
- If any "r" is identified, _Salmo_ will set the seed to a random number between 0 and 4294967295.
- Otherwise, it will interpret the value as an unsigned int32. Therefore, the suggested input value is between 0 and 4294967295.

`verbose`: verbose option
- `1`: all on 
- `2`: switch off flushing
- `99`: silent


## 2. Input maps

`nside`: N_side parameter of HEALPix input maps
- It has to be a power of 2.

`N_z_map`: number of redshift slices of maps
- This determines how much you want to slice your universe.
- It can be `-1`. See `bin_z_map` for details.

`bin_z_map`: bin edge values for input map redshifts
- If `N_z_map > 0`, `bin_z_map` should have `N_z_map+1` values.
- If `N_z_map < 0`, redshifts are assumed to have equal binning. The first 3 values of `bin_z_map` are successively read as lower value, upper value, and binwidth. The other values are ignored.
- Example 1, 8 equal bins between 0.2 and 1:
```
N_z_map    -1
bin_z_map  0.2  1.0  0.1
```
- Example 2, 4 unequal bins defined by edges:
```
N_z_map    4
bin_z_map  0.1  0.4  0.65  0.85  1.0
```

`denPrefix`: prefix for input density maps  
`lenPrefix`: prefix for input lensing maps
- These can be a relative or an absolute path. 
- The density map file name is composed of `denPrefix` + `runTag` + `_f1z%d.fits`.
- The lensing map file name is composed of `lenPrefix` + `runTag` + `_f2z%d.fits`.
- If `doLensing` does not have `1`, then `lenPrefix` can be empty.

`runTag`: tag for identifying different runs
- This is specifically designed for running different mocks of identical settings.
- Users only have to modify this variable to change file names.


## 3. Selection functions

`nbTypes`: number of types of galaxies
- A "type" is a selection of galaxies sharing the same properties: mask, redshift distribution, number density, and shape noise.
- If you are simulating for 2 surveys, you will naturally use different types.
- If your survey has different patches and the properties are different, you can use different types.
- If you split galaxies into 5 tomographic bins, then you might use at least 5 types.
- If you have 2 surveys which have galaxies in common, you can reconstruct different selection functions for double- and single- selected galaxies, and treat them as different types.
- The maximal number of types is 64. However, you will want to monitor your memories if you use more than 15 types.


`maskPath`: path to the mask for a given type  
`nOfZPath`: path to the n(z) for a given type
- These variables have to be followed by an integer, then a string.
- `maskPath` and `nOfZPath` are actually 2 arrays of string. 
- These needs to appear after `nbTypes` in `.par`, since _Salmo_ needs to read `nbTypes` first to allocate memories for arrays.
- The integer is the index, starting from `0` and should not exceed `nbTypes-1`.
- The string is the path to the mask or n(z) and can be relative or absolute.
- See [Prepare input files](https://github.com/Linc-tw/salmo/wiki/Prepare-input-files) for the file formats.
- All indices have to be specified.

`n_gal`: galaxy number densities
- This is a float array.
- The unit is arcmin^-2.
- The k-th value is for type k galaxies.
- The array length has to be `nbTypes`.


## 4. Lensing & outputs
```
doNoise		2			## [int] 0 = no, 1 = yes, 2 = output both
doWgt		1			## [int] 0 = no, 1 = yes
signConv	1			## [int] 0 = athena, 1 = treecorr

sigma_eps	0  0.29
					## [float array] Ellipticity dispersion, sigma_eps^2 = 0.5 * (<epsilon_1^2> + <epsilon_2^2>) = sigma_kappa^2
					##   The k-th value for type k galaxies
					##   The length should be nbTypes.
					##   Ignored if doNoise = 0

doLensing	0  1
					## [int array] 0 = no, 1 = yes
					##   The k-th value for type k galaxies
					##   The length should be nbTypes.

outPrefix	../demo/output/galCat
					## [string] Prefix for output files
					##   Output file names are "%s%s%s.fits" % (outPrefix, runTag, fileTag) where fileTag is generated automatically.

outStyle	64			## [int] Output style
					##    1 = all galaxies in one file
					##    2 = two files, one w/ lensing, one w/o
					##   64 = one file per type
```

## 5. Variable depth
```
doVariableDepth		0		## [int] 0 = no, 1 = apply the below settings

nbDepthMaps	0			## [int] Number of depth maps
#depthMapPath	0	-
#depthMapPath	1	-
					## [1 int, 1 string] Index of type and path to depth map for that type

N_depth		0			## [int] Number of depth bins
bin_depth	
					## [int] Bin edge values for depth bins

nbTomo		0			## [int] Number of tomographic bins
a_n_gal		
					## [int array] Slope parameters for n_gal = a*depth + b
					##   The k-th value for the k-th tomographic bin
b_n_gal		
					## [int array] Intercept parameters for n_gal = a*depth + b
					##   The k-th value for the k-th tomographic bin
a_sigma_eps	
					## [int array] Slope parameters for sigma_eps = a*depth + b
					##   The k-th value for the k-th tomographic bin
b_sigma_eps	
					## [int array] Intercept parameters for sigma_eps = a*depth + b
					##   The k-th value for the k-th tomographic bin

#VD_nOfZPath	0	-
#VD_nOfZPath	1	-
					## [1 int, 1 string] Path to variable depth n(z)
					##   index = ind_depth + ind_tomo * N_depth
```

