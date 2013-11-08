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
* Optional: [doxygen](http://www.stack.nl/~dimitri/doxygen/) if you want to build the documentation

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

## Run the configure script in the build directory
## /path/to/${conduit}-seq.mak is the absolute path to the GASNet
## Makefile fragment. E.g, use
## "bupc_path/opt/opt/include/aries-conduit/aries-seq.mak" for the
## GASNet aries conduit on Edison (Cray XC30).  Or use
## "gasnet_install_path/include/mpi-conduit/mpi-seq.mak" for the
## GASNet mpi conduit.  

mkdir upcxx_build
cd upcxx_build
../upcxx/configure --with-gasnet=/path/to/${conduit}-seq.mak --prefix=/path/to/install CXX=my_c++_compiler CC=my_c_compiler 

```
Here are some examples for common platforms:
* Mac OS with clang compilers and GASNet mpi-conduit 
```
#!sh
## mpicxx is the MPI C++ compiler wrapper
../upcxx/configure --with-gasnet=$HOME/upc_runtime_install/opt/include/mpi-conduit/mpi-seq.mak --prefix=/tmp/upcxx_install CC=clang CXX=mpicxx
```

* NERSC Edison (Cray XC30)
```
#!sh
 ../upcxx/configure --with-gasnet=/usr/common/ftg/upc/2.18.0/PrgEnv-intel-5.0.41-13.1.3.192/runtime/inst/opt/include/aries-conduit/aries-seq.mak --prefix=$HOME/upcxx_install CC=cc CXX=CC
```
Tips: You may use the pre-installed GASNet (part of Berkeley UPC) on NERSC systems by
```
#!sh
module load bupc
which upcc ## find out the installation path of BUPC
## if the output is /usr/common/ftg/upc/2.18.0/PrgEnv-intel-5.0.41-13.1.3.192/runtime/inst/bin/upcc
## then the gasnet path is /usr/common/ftg/upc/2.18.0/PrgEnv-intel-5.0.41-13.1.3.192/runtime/inst/opt/include/aries-conduit/aries-seq.mak
## I.e., replace bin/upcc with opt/include/${conduit-name}/${conduit}-seq.mak
```

Don't forget to make and make install
```
#!sh
make
make install
```

### 4. Check the UPC++ installation
``` 
#!sh
cd /path/to/install
## There should be some UPC++ example executables in bin.
## include /path/to/install/include/upcxx.mak in the Makefile of your upcxx app.
```

### Contact: upcxx@googlegroups.com ###