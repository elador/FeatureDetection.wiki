##  Installation instructions for the whole software framework, including a first run example, for a clean ubuntu 12.04 installation (64bit)

$sudo apt-get install git git-cola cmake cmake-qt-gui

$cd ~ && mkdir ffd && cd ffd

$git clone https://github.com/elador/FeatureDetection.git

$cd FeatureDetection

$git checkout refact

$cd ..

$sudo apt-get install libboost-all-dev libopencv-dev

$mkdir build && cd build

$mkdir Debug && cd Debug

$cp ../../FeatureDetection/initial_cache.cmake.template ../../FeatureDetection/initial_cache.cmake

$cmake -C ../../FeatureDetection/initial_cache.cmake -D CMAKE_BUILD_TYPE=Debug ../../FeatureDetection/

$http://www.mathworks.co.uk/products/compiler/mcr/

