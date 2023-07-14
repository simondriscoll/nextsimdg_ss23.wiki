Welcome to the nextsimdg_ss23 wiki! 

# Compilation instructions for Ubuntu. 

Before compiling the project the following libraries need to be installed

##  netcdf-4 library

NetCDF library can be installed in Ubuntu using `sudo apt-get install libnetcdf-dev libnetcdf-c++4-dev`

## boost library 

Boost library can be installed using `sudo apt-get install boost`

## Eigen3.4 library 

The version of this library is newer than the one that can be found in the Ubuntu repo's. To install download version [3.4.0](https://gitlab.com/libeigen/eigen/-/tags/3.4.0). Extract the file into a directory referred to as the `<source_dir>`. Then perform the following commands
`mkdir ~/.local/lib/eigen-3.4.0; cd ~/.local/lib/eigen-3.4.0; cmake <source_dir>; make install

## Catch2 

To install Catch2 version 2 run 
`git clone git clone https://github.com/catchorg/Catch2.git -b v2.x`
Go into the `Catch2` directory and run `cmake -Bbuild -H. -DBUILD_TESTING=OFF` then run `sudo cmake --build build/ --target install`. 

## Compile neXtSIM_DG 

Clone this repo. Go into `nextsimdg_ss23` (or the directory into which you cloned the repo). Then run `cmake CMakeLists.txt` followed by `make`. If cmake fails, run `rm CMakeCache.txt` before retrying. 

