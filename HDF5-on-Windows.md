Using the precompiled binaries from hdfgroup.org:

### Method 1
* Use the C:\Program Files\HDF_Group\HDF5\1.8.10\cmake\hdf5\FindHDF5.cmake
* Edit it: Line 47, $ENV{HDF5_ROOT} ==> no ENV
* Use initial_cache and specify set( HDF5_ROOT "C:/Program Files/HDF_Group/HDF5/1.8.10/" CACHE STRING "HDF5 search location" )
* Add this to the module path in every lib/app that uses it: SET( CMAKE_MODULE_PATH ${HDF5_ROOT}/cmake/hdf5 )

### Method 2
* Use the FindHDF5.cmake that comes with cmake. Maybe avoid some of the hassle above and can use a clean way with initial_cache.cmake?