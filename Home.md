Welcome to the FeatureDetection wiki!

## Installation instructions
### Linux
1. Create a dir for the whole project, e.g. `cd ~ && mkdir ffd && cd ffd`
2. Checkout the code: `git ...`. It will create a directory ~/ffd/FeatureDetection/ with all the source files. This is your **source**-directory.
3. `mkdir build && cd build`. This is your **build**-directory. We will build the projects in here.
4. Run `cmake -C ..\FeatureDetection\initial_cache.cmake ..\FeatureDetection`. A Makefile will be built in this directory.
* If some library can't be found, edit ~/ffd/FeatureDetection/initial_cache.cmake.
5. Type `make` to build everything.
6. Run e.g. `~/ffd/build/ffpDetectApp/ffpDetectApp`.

Note: In the future, there will be an install command that installs the built libs and programs to some dir like ~/ffd/bin/. This is a TODO.

### Windows
Mostly same as above. TODO.
Recommended: Use git gui... URL...

### Dependencies
libFeatureDetection needs Matlab (libmat, libmx) and OpenCV (core, imgproc, highgui).
ffpDetectApp needs Matlab (libmat, libmx) and OpenCV (core, imgproc, highgui) and boost (boost_program_options).