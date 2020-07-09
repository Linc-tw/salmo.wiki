## Minimal usage

Execute in `build`:
```
./salmo
```
and the user should see a help message. This is actually an alias of:
```
./salmo ../param/salmoParam.par -1
```
The user can also execute:
```
./salmo default -1
```
where `default` is an alias of `../param/salmoParam.par`.  
If not executed from `build`, the alias will not work.

The above line shows how a normal usage of _Salmo_ is like:
```
./salmo PATH TASK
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
- `4`: generate a mock using a "ratio mask" & _Flask_ maps obtained from the C_ell approach

Reminder provided by:
```
./salmo PATH TASK -h
```

## What does each task do exactly?
**TODO**

## More flexible execution of _Salmo_

The general command is:
```
./salmo PATH TASK KEY=VALUE
```
A very typical usage to generate mocks with the identical settings for many times.  
Without modifying `.par`, one can add `runTag=VALUE` in the command line. For example:
```
./salmo default 3 runTag="_run0"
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
./salmo PATH TASK
./salmo PATH TASK -h
./salmo PATH TASK KEY=VALUE
```