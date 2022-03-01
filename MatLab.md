### Clear the MATLAB toolbox file path cache

Reference: [Toolbox Path Caching in MATLAB](http://www.mathworks.com/help/matlab/matlab_env/toolbox-path-caching-in-the-matlab-program.html#f8-25201) (MATLAB doc)


If MATLAB is picking up stale code from the toolbox area, you can fix this by clearing the toolbox cache using one of two methods:

_Method 1: Thru UI_

* File -> Preferences -> General
* Click Update Toolbox Path Cache button

_Method 2: Thru command line_

* Type the following two commands in the command window
  * rehash toolbox
  * rehash toolboxcache


### Auto-add paths at startup
* Edit file: MATLAB\R2010a\toolbox\local\matlabrc.m
* Goto bottom of file
* Add...
```
addpath(genpath(strcat(matlabroot,'\toolbox\dm-matlab-messageQueue')));
```


### Understanding Position
* pos = distance from left, distance from bottom, width, height
* set(handle, 'Position', pos)


### Helpful Shortcuts
* fcd _FUNCTION_NAME_ - finds the function on the current path and changes to the directory where the file defining the function lives
