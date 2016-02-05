Welcome to the TORSCHE wiki!

***

A very brief instruction on how to get TORSCHE running on Mac OS X.

1. Follow the instruction to download and place the scheduling/ folder into MATLAB toolbox.
2. **DO NOT** RUN MAKE.
3. Download necessary mex file for Mac OS X (they are not included in this repository) from [here](https://github.com/blegat/glpkmex).

4. Put the files inside the scheduling/private/ folder.

5. All done! You can try running some example problem [here](http://rtime.felk.cvut.cz/scheduling-toolbox/manual/algorithms-scheduling.php).

Again, **DO NOT** attempt to make or compile the glpk library, they are extremely outdated and does not work. (Doing so will also replace one of the important script with useless code)

***