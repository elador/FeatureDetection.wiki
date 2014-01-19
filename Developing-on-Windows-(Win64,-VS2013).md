Download the hdf5 source.

Change:

SET (HDF5_BUILD_FORTRAN OFF CACHE BOOL "Build FORTRAN support" FORCE) # on

SET (HDF5_ENABLE_Z_LIB_SUPPORT OFF CACHE BOOL "Enable Zlib Filters" FORCE) # on

SET (HDF5_ENABLE_SZIP_SUPPORT OFF CACHE BOOL "Use SZip Filter" FORCE) # on

SET (HDF5_ENABLE_SZIP_ENCODING OFF CACHE BOOL "Use SZip Encoding" FORCE) # on

More info: INSTALL_CMake.txt

Follow those steps... use cacheinit... something along:

C:\Users\Patrik\Documents\GitHub\hdf5_vc12_64\build>cmake -C ..\HDF5-1.8.12\conf
ig\cmake\cacheinit.cmake -G "Visual Studio 12 Win64" ..\HDF5-1.8.12\


Open question: Compile hdf5 as Release _and_ Debug, put in the same folder, and see what cmake does.



Remember to close and re-open the console after changing PATH

del CMakeCache.txt or Clear build-folder after changing Generator, ...sometimes variables

vars get cached...

KinectSDK: might need to restart after instl (because system env var)