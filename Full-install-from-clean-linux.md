##  Installation instructions for the whole software framework, including a first run example, for a clean ubuntu 12.04 installation (64bit)

### Dependencies from repo: git, cmake, opencv, boost

`$sudo apt-get install git git-cola cmake cmake-qt-gui libboost1.48-all-dev libopencv-dev`

### The FeatureDetection library

`$cd ~ && mkdir ffd && cd ffd`

`$git clone https://github.com/elador/FeatureDetection.git`

`$cd FeatureDetection`

`$git checkout refact`

`$cd ..`

`$mkdir build && cd build`

`$mkdir Debug && cd Debug`

`$cp ../../FeatureDetection/initial_cache.cmake.template ../../FeatureDetection/initial_cache.cmake`

### Dependency: Matlab compiler runtime

DL v2013, 64bit: http://www.mathworks.co.uk/products/compiler/mcr/

`$unzip MCR_R2013a_glnxa64_installer.zip`

`$./install`

Install to /home/patrik/MCR. Could possible also install into system, but UNTESTED ATM.

edit /home/patrik/ffd/FeatureDetection/initial_cache.cmake, set

> set( MATLAB_ROOT     "/home/patrik/MCR/v81"    CACHE STRING "Matlab search location" ) # Linux

### Update to gcc 4.7 or better 4.8:

`sudo add-apt-repository ppa:ubuntu-toolchain-r/test`

`sudo apt-get update`

`sudo apt-get install gcc-4.8 g++-4.8`

`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 20`

`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 20`

`sudo update-alternatives --config gcc`

`sudo update-alternatives --config g++`

### Build our software!

At this point, you could edit ~/ffd/FeatureDetection/CMakeLists.txt to only build the apps you need.

`$cmake -C ../../FeatureDetection/initial_cache.cmake -D CMAKE_BUILD_TYPE=Debug ../../FeatureDetection/`

`$make VERBOSE=1`

### Temporary fix for the compile error:

Now the build fails... manually

`cd adaptiveTrackingApp`

manually copy the gcc-command that fails, paste it, and add "-lLogging" at the end of the command. 

If you also want to build ffpDetectApp, add "-lboost_filesystem -lmat -lopencv_highgui -L/home/patrik/ffd/build/Release/libLogging -lLogging" 

**FINISHED!**

run `./adaptiveTrackingApp -c path_to_default.cfg -d 0`

Edit detector-paths in file path_to_default.cfg!

### Also make a _release_ build:
`$cd ~/ffd/build && mkdir Release && cd Release`

`$cmake -C ../../FeatureDetection/initial_cache.cmake -D CMAKE_BUILD_TYPE=Release ../../FeatureDetection/`

Continue as described above for Debug-build.

### OpenCV from source: SKIP this for now, 2.3.1 from REPO works!!!

`mkdir ~/opencv && cd ~/opencv`

`sudo apt-get install ffmpeg libgstreamer0.10-dev libgtkglext1-dev libgstreamer-plugins-base0.10-dev libgstreamer0.10-0-dbg libv4l-dev`

`git clone git://github.com/Itseez/opencv.git`

`mkdir build && cd build`

`cmake-gui ../opencv`

Hit "Configure" a few times

CMAKE_INSTALL_PREFIX to /home/patrik/opencv/install/
EXECUTABLE_OUTPUT_PATH to /home/patrik/opencv/install/bin/
OPENCV_CONFIG_FILE_INCLUDE_DIR to /home/patrik/opencv/install
CMAKE_BUILD_TYPE release, then debug

Hit "Generate".

Goto console and "make", "make install".

edit /home/patrik/ffd/FeatureDetection/initial_cache.cmake, set

set( OpenCV_DIR   "/home/patrik/opencv/install/share/OpenCV"   CACHE STRING "OpenCV config dir, where OpenCVConfig.cmake can be found" ) # Linux, openCV from git (self-built)


## REQUIRED VERSIONS
Boost 1.48.0 works

opencv 2.3.1 seems to work

g++ 4.7.2, 4.8 is prefered!