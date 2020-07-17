## Minimal usage

Execute in `build`:
```bash
$ ./salmo
```
and the user should see a help message. This is actually an alias of:
```bash
$ ./salmo ../param/salmoParam.par -1
```
The user can also execute:
```bash
$ ./salmo default -1
```
where `default` is an alias of `../param/salmoParam.par`.  
If not executed from `build`, the alias will not work.

The above line shows how a normal usage of _Salmo_ is like:
```bash
$ ./salmo PATH TASK
```
where 
- `PATH` is the path to any parameter file
- `TASK` is the index of the task to do

## What are different tasks?

Here is a list of what _Salmo_ does for different value of `TASK`:
- `-2`: print all parameters
- `-1`: print help messages
- `0`: execute what is in the sandbox
- `1`: do nothing (the original functionality has been deactivated)
- `2`: generate a mock using a "type mask" & _Flask_ maps obtained from the LOS approach
- `3`: generate a mock using a "ratio mask" & _Flask_ maps obtained from the LOS approach (recommended)
- `4`: generate a mock using a "ratio mask" & _Flask_ maps obtained from the _C\_ell_ approach

Reminder provided by:
```bash
$ ./salmo PATH TASK -h
```

## What does each task do exactly?

All available tasks (`TASK=2`, `3`, and `4`) generate mocks. However, there are some subtle difference between them.

### `TASK=2`

By executing this, all masks are assumed to be binary (either 0 or 1). Then _Salmo_ will use a different data structure to stock masking information which saves memories. The maximal number of types is 64 in this case.

The lensing maps are interpreted as **at the upper edges** of redshift bins, **not** at the center of bins. If users use _Flask_ to generate lensing maps, they have to be obtained from the LOS approach.

### `TASK=3`

By executing this, masks can be non-binary. The mask values are interpreted as "ratio to the mean density". That means, if the underlying matter density is the same, then on average one would expect 3 times more galaxies in a pixel of `1.5` than another of `0.5`. If you want to use this property to elegantly account for some spatial variability of your survey, beware that the average non-zero value of your mask should be `1.0`. Otherwise, the output galaxy density will not match to the input `n_gal`.

For the lensing map part, it is identical to `TASK=2`.

This task is the recommended option.

### `TASK=4`

For the mask part, it is identical to `TASK=3`.

The lensing maps are interpreted as **at the center** of redshift bins, **not** at the upper edges of bins. If users use _Flask_ to generate lensing maps, they have to be obtained from the _C\_ell_ approach.


## More flexible execution of _Salmo_

The general command is:
```bash
$ ./salmo PATH TASK KEY=VALUE
```
A very typical usage to generate mocks with the identical settings for many times.  
Without modifying `.par`, one can add `runTag=VALUE` in the command line. For example:
```bash
$ ./salmo default 3 runTag="_run0"
```
then the value of `runTag` in `.par` will be overwritten by `"_run0"`.  
By changing `runTag` dynamically, different input maps will be read 
and different output catalogues will be generated without having name conflicts.

**Important**:   
Only non-array parameters can be updated by `KEY=VALUE`.
That means, `maskPath` & `nOfZPath` cannot be updated via command lines.


## Summary

Execute in `build`:
```bash
$ ./salmo PATH TASK
$ ./salmo PATH TASK -h
$ ./salmo PATH TASK KEY=VALUE
```