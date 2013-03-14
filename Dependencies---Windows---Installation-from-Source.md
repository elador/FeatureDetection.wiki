# Installation of dependencies
## OpenCV
1. Go to e.g. C:\opencv
1. `git clone git://code.opencv.org/opencv.git`
1. `mkdir build`, `cd build`, `cmake-gui ../opencv`
1. Choose between x86 and 64. Set the install dir. Ideally we want something like this:
 * C:\opencv\
     * opencv\		#source
     * build\		#cmake VS files
     * install32\	#install folder
     * install\		#install folder 64bit
1. Choose all options, hit configure a few times, then finally hit generate
1. Open and build the whole solution in VisualStudio, then manually run the INSTALL target.



Path:
D:\opencv\bin\Release;
D:\opencv\bin\Debug;
D:\boost\install\lib\;
C:\Program Files\MATLAB\R2012b\bin\win64

Probably: (System path)
C:\Program Files\HDF_Group\HDF5\1.8.10\bin