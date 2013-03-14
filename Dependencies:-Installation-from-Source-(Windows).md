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
1. If necessary, redo the procedure for the 32-bit libs. Change the install-dir accordingly.

## Boost
1. Download the source from boost.org, unzip into e.g. C:\boost\
1. Open a 32- or 64-bit MSVC command-prompt
1. Hit `bootstrap`
If you only want to build certain libraries, you can do: `./bootstrap.sh --show-libraries` or  `./bootstrap.sh --with-libraries=program_options,filesystem,system,random` (Note: Doesnt seem to work on windows?)
1. 32-bit: `.\b2 -j5 --build-type=complete --prefix=C:\boost\install32\ --exec-prefix=C:\boost\install32\ --libdir=C:\boost\install32\lib\ --build-dir=C:\boost\build32\ install`
1. 64-bit: `.\b2 -j5 architecture=x86 address-model=64 --build-type=complete --prefix=C:\boost\install\ --exec-prefix=C:\boost\install\ --libdir=C:\boost\install\lib\ --build-dir=C:\boost\build\ install` (Note: maybe add --without-python)
1. Finished!

## Maybe add those to the runtime path
Path:
* C:\opencv\bin\Release;
* C:\opencv\bin\Debug;
* C:\boost\install\lib\;
* C:\Program Files\MATLAB\R2012b\bin\win64

Probably: (System path)
C:\Program Files\HDF_Group\HDF5\1.8.10\bin


## Some random notes (mostly on linux)
Lx: evtl sudo apt-get install python-dev (or dont build boost.python), sudo apt-get install libbz2-dev

Linux: 	./b2 -j5 architecture=x86 address-model=64 --layout=tagged/versioned --build-type=complete --prefix=/home/patrik/boost/install/ --exec-prefix=/home/patrik/boost/install/ --libdir=/home/patrik/boost/install/lib/ --build-dir=/home/patrik/boost/build/ install

64bit cmd? "C:\Program Files\Microsoft SDKs\Windows\v7.1\Bin\setenv.cmd"  /Release  /x64 ?

maybe toolset=msvc-11.0

if 32 & 64 in one folder doesnt work (FindXXX searches always in \bin\...?) then do 2 folder like in opencv install32/64

What goes where: #.\b2 -j5 architecture=x86 address-model=64 --build-type=complete --prefix=C:\boostp\archindep\ --exec-prefix=C:\boostp\archdep\ --libdir=C:\boostp\archdep\x64\ --includedir=C:\boostp\archindep\include\ --build-dir=C:\boostp\tmpbuilddir\ install