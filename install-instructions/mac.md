###  0. Prerequisite tools and packages ###
* [Xcode](https://developer.apple.com/xcode/downloads/) for the Clang compilers (GCC should be OK too)
* GNU make and autotools (autoconf, automake and libtool)
* Python and BASH
* Recommend but optional: [MPICH](https://www.mpich.org/downloads/) (OpenMP is not tested) so you can use the mpi-conduit in GASNet for multi-node execution on your MAC
* Optional: [doxygen](http://www.stack.nl/~dimitri/doxygen/) if you want to build the documentation

###  1. Obtain the upcxx source code from the git repo ###
If you're a first-time user, here is a general tutorial about how to clone a git repo from Bitbucket: [link](https://confluence.atlassian.com/display/BITBUCKET/Clone+Your+Git+Repo+and+Add+Source+Files)

For example, 
```
#!sh
     git clone git@bitbucket.org:upcxx/upcxx.git  
     git checkout develop  ## get the latest features from the develop branch
```
or
```
#!sh
     git clone https://bitbucket.org/upcxx/upcxx.git
     git checkout develop  ## get the latest features from the develop branch
```


### 2. Install GASNet.  Please see https://bitbucket.org/upcxx/upcxx/wiki/GASNet%20Installation ###

### 3. Configure and build UPC\+\+ ###
Generate the configure script 
``` 
#!sh
cd upcxx
./Bootstrap.sh
cd ..
```

Create an empty build directory and run the configure script in it. 
```
#!sh
mkdir upcxx_build
cd upcxx_build
## mpicxx is the MPI C++ compiler wrapper for clang++
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=$HOME/upcxx_install CC=clang CXX=mpicxx
```

Next is the easy part: make and make install
```
#!sh
make
make install
```

### 4. Check the UPC++ installation
``` 
#!sh
cd /path/to/upcxx_install
```
UPC\+\+ headers files are in "include" and libraries files are in "lib".  In addition, you may find the UPC\+\+ complier wrapper (upc++), environment shell scripts (upcxx_vars.sh) and some example executables in "bin".  