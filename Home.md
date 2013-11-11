### UPC\+\+ is a PGAS extension for C\+\+. ###

### [Quick tutorial for writing UPC++ programs](https://bitbucket.org/upcxx/upcxx/wiki/Quick%20Tutorial) ###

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
Generate the configure script 
``` 
#!sh
cd upcxx
autoreconf -i
cd ..
```

Create an empty build directory and run the configure script in it. 
```
#!sh
mkdir upcxx_build
cd upcxx_build
../upcxx/configure --with-gasnet=/path/to/${conduit}-seq.mak --prefix=/path/to/install CXX=my_c++_compiler CC=my_c_compiler 
## "/path/to/${conduit}-seq.mak" is the absolute path to the GASNet Makefile fragment. 
## E.g, "gasnet_install_path/include/mpi-conduit/mpi-seq.mak" for the GASNet mpi conduit.  
```

Here are some examples for common platforms:

* Mac OS with clang compilers and GASNet mpi-conduit 
```
#!sh
## mpicxx is the MPI C++ compiler wrapper
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=upcxx_install CC=clang CXX=mpicxx
```

* NERSC Edison (Cray XC30) with the default Intel compilers and GASNet aries-conduit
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
cd /path/to/upcxx_install
```
UPC\+\+ headers files are in "include" and libraries files are in "lib".  In addition, you may find some UPC\+\+ example executables in "bin".  

## Running UPC++ applications
You can run UPC\+\+ applications in the same way as you would for MPI or GASNet applications.  For example,
```
#!sh
mpirun -np 4 ./hello
aprun -n 128 ./hello
```
Occasionally, you may need to set some GASNet environment variables.  For example, 
```
#!sh
export GASNET_MAX_SEGSIZE='128MB'  ## increase the global address space per process
mpirun -np 4 ./app
```
Please see [GASNet documentation](http://gasnet.lbl.gov/) for complete info about available knobs.

## Building UPC++ applications

### 1. include <upcxx.h> in your code
```
#!c++
#include <upcxx.h>
```

### 2. include "upcxx_install/include/upcxx.mak" in the Makefile of your upcxx app.
```
#!make
## Add the following line in the UPC++ application Makefile
include $(UPCXX_INSTALL_DIR)/include/upcxx.mak

## Example rule for compiling a UPC++ source file in your Makefile
matmul.o: matmul.cpp matrix.h verify.cpp
  $(CXX) $(UPCXX_CXXFLAGS) -o $@ -c $<

## Example rule for linking a UPC++ executable
matmul: matmul.o
  $(CXX) $(LDFLAGS) $(UPCXX_LDFLAGS) -o $@ $^ $(UPCXX_LDLIBS) $(BLAS)
```

Please see upcxx/examples/matrixmul/Makefile for a complete example.

### If you have questions or suggestions about UPC\+\+, or would like to contribute to UPC\+\+ , please contact: *upcxx@googlegroups.com*. ###