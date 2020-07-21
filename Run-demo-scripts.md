In `demo`, users can find 4 `python` scripts. It is not necessary to run _Salmo_ through scripts. These rather provide examples for users who want to set up their own analyses.

Usage:
```bash
$ cd demo
$ python file_preparation.py
$ python flask_salmo_wrapper.py ## This needs a bit configuration.
$ python unitary_test.py
$ python visualization.py
```
The paths are configured as being executed in `demo` in order to work. If users want to execute them from elsewhere, then they might have to change some paths therein. 

### `file_preparation.py`

The masks and redshift distribution files contained in `demo/input` are generated from this script.

### `flask_salmo_wrapper.py`

This script provides an example to wrap _Flask_ and _Salmo_ together. In order to make this script work, users have to configure `FLASK_EXEC` to the location the _Flask_ executable on their own machine.

Users can also change the `runInd` value in `__main__` to make other runs. However, only `runInd=0` can pass the unitary test.

The `callFlask` function calls _Flask_ twice. The first call creates galaxy density maps with matter _C\_ell_ scaled by `GALAXY_BIAS`-squared. The second call creates matter density maps with unscaled matter _C\_ell_ to yield lensing maps. We keep the same seed so that the galaxy and lensing maps stay coherent.

If the galaxy bias is not 1 but a different constant, then only matter _C\_ell_ is required as we can use `SCALE_CLS` in _Flask_ to scale it. Still 2 _Flask_ calls: the first one with `SCALE_CLS` set to bias-squared, and the second one without scaling but with the same seed. 

Both `callFlask` and `callSalmo` show how to change parameter values dynamically in a command line.

### `unitary_test.py`

This script provides a unitary test. Users can either execute 
```bash
$ cd demo
$ python flask_salmo_wrapper.py
```
or 
```bash
$ cd build
$ ./salmo default 3 seed=2718281828
```
The first one will overwrite existing _flask_ maps and create new catalogues. The second will only provide the latter. In both cases, the new galaxy catalogues are supposed to be identical to `output/galCat_ref_type%d.fits`.

### `visualization.py`


