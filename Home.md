### UPC\+\+ is a PGAS extension for C\+\+. ###

## UPC++ Application Examples ##
* Embree (ray tracing kernels): https://github.com/mbdriscoll/embree/tree/upcxx
* Convergent Matrix: https://github.com/swfrench/convergent-matrix
* GUPS, Sample Sort, 2-D FFT, Matrix Multiplication, LULESH in the upcxx/examples directory

## Installing UPC\+\+ ##

###  0. Prerequisite tools and packages ###
* C and C\+\+ compilers, such as gcc/g\+\+, clang/clang\+\+, icc/icpc, xlc/xlC, cc/CC 
* GNU make and autotools (autoconf, automake and libtool)
* Optional: MPI (e.g., MPICH or Open MPI) if you want to use the mpi-conduit in GASNet
* Optional: doxygen if you want to build the documentation

###  1. Obtain the upcxx source code from the git repo ###

```
#!sh
     git clone git@bitbucket.org:upcxx/upcxx.git  ## using ssh protocol 
     git clone https://bitbucket.org/upcxx/upcxx.git  ## using https protocol
```


### 2. Install GASNet.  Please see https://bitbucket.org/upcxx/upcxx/wiki/GASNet%20Installation ###

### 3. Configure and build UPC\+\+ ###

``` 
#!sh
## Generate the configure script 
cd upcxx
autoreconf -i
cd ..

## Run the configure script in the build directory and make
## /path/to/${conduit}-seq.mak is the absolute path to the GASNet
## Makefile fragment. E.g, use
## "bupc_path/opt/opt/include/aries-conduit/aries-seq.mak" for the
## GASNet aries conduit on Edison (Cray XC30).  Or use
## "gasnet_install_path/include/mpi-conduit/mpi-seq.mak" for the
## GASNet mpi conduit.  

mkdir upcxx_build
cd upcxx_build
../upcxx/configure --with-gasnet=/path/to/${conduit}-seq.mak --prefix=/path/to/install CXX=my_c++_compiler CC=my_c_compiler 
make 
make install
```
Different platforms and software environments may require using different GASNet configure options. And here are some examples for common platforms:



### 4. Check the UPC++ installation
``` 
#!sh
cd /path/to/install
## There should be some UPC++ example executables in bin.
## include /path/to/install/include/upcxx.mak in the Makefile of your upcxx app.
```

### Contact: upcxx@googlegroups.com ###