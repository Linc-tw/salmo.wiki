Most information is already specified in the `.par` file.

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
- Otherwise, it will interpret the value as an `uint32` (unsigned 32-bit integer). Therefore, the suggested input value is between 0 and 4294967295 (2^32-1).

`verbose`: verbose option
- `1`: all on 
- `2`: switch off flushing
- `99`: silent


## 2. Input maps

`nside`: _N\_side_ parameter of HEALPix input maps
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
`nOfZPath`: path to the _n(z)_ for a given type
- These variables have to be followed by an integer, then a string.
- `maskPath` and `nOfZPath` are actually 2 arrays of string. 
- These needs to appear after `nbTypes` in `.par`, since _Salmo_ needs to read `nbTypes` first to allocate memories for arrays.
- The integer is the index, starting from `0` and should not exceed `nbTypes-1`.
- The string is the path to the mask or _n(z)_ and can be relative or absolute.
- See [Prepare input files](https://github.com/Linc-tw/salmo/wiki/Prepare-input-files) for the file formats.
- All indices have to be specified.

`n_gal`: galaxy number densities
- This is a `float` array.
- The unit is arcmin^-2.
- The _k_-th value is for type _k_ galaxies.
- The array length has to be `nbTypes`.


## 4. Lensing & outputs

`doNoise`: decide which signals to compute
- `0`: output noise-free lensing signal
- `1`: output noisy lensing signal
- `2`: output both noise-free and noisy signals in catalogues
- Users can retrieve pure shape noise from the outputs of option `2`. Let `g_1` and `g_2` be the noise-free signal. Let `eps_1` and `eps_2` be the noisy signal. Shape noise can be obtained from the following `python` script:
```python
def subtractNoise(g_1, g_2, eps_1, eps_2):
  g   = g_1 + 1j * g_2
  g_c = g_1 - 1j * g_2
  eps = eps_1 + 1j * eps_2
  
  e = (eps - g) / (1.0 - g_c*eps)
  e = np.array([e.real, e.imag])
  return e 
```

`doWgt`: decide whether to output weights
- `0`: no weight column
- `1`: output uniform weight for all galaxies
- This is for creating a dummy `weight` column to avoid I/O problems from other scripts. Sophisticated weight sampling has not yet been implemented.

`signConv`: sign convention for lensing signal
- `0`: The shear phase angle is defined with regard to the East (increasing RA).
- `1`: The shear phase angle is defined with regard to the West (decreasing RA).
- If you use _Athena_ to calculate shear correlations, use `signConv=0`.
- If you use _TreeCorr_ to calculate shear correlations, use `signConv=1`.
- If you use `flip='geo'` in _healpy_ to visualize catalogues, use `signConv=0`.
- If you use `flip='astro'` in _healpy_ to visualize catalogues, use `signConv=1`.

`sigma_eps`: ellipticity dispersion
- This is a `float` array.
- The _k_-th value is for type _k_ galaxies.
- The array length has to be `nbTypes`.
- The dispersion is for single component. This means _sigma_eps^2 := 0.5 * (<epsilon_1^2> + <epsilon_2^2>)_.
- This variable is ignored if `doNoise=0`.

`doLensing`: decide whether to compute lensing signals
- This is an array of `0` or `1`.
- The _k_-th value is for type _k_ galaxies.
- The array length has to be `nbTypes`.
- `0`: no lensing
- `1`: do lensing
- If all values are `0`, _Salmo_ can be executed without providing lensing maps.

`outPrefix`: prefix for output files
- Output file names are `outPrefix` + `runTag` + `fileTag` + `.fits`. Here `fileTag` is generated automatically depending on `outStyle`.

`outStyle`: output style
- `1`: put all galaxies in one file
- `2`: put all `doLensing=0` galaxies in one file, all `doLensing=1` galaxies in another
- `64`: one file per type


## 5. Variable depth

For a normal usage, just put `doVariableDepth=0` and do not worry about this section. 

For advanced users who want to account for spatial variability of a survey, please read the [dedicated page](https://github.com/Linc-tw/salmo/wiki/Spatial-variability).

