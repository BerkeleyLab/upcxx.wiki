### UPC\+\+ is a PGAS extension for C\+\+. ###

* [Install UPC++](https://bitbucket.org/upcxx/upcxx/wiki/Install) 
* [Quick tutorial for writing UPC++ programs](https://bitbucket.org/upcxx/upcxx/wiki/Quick%20Tutorial) 

## UPC++ Application Examples ##
* Embree (ray tracing kernels): https://github.com/mbdriscoll/embree/tree/upcxx
* Convergent Matrix: https://github.com/swfrench/convergent-matrix
* GUPS, Sample Sort, 2-D FFT, Matrix Multiplication, LULESH in the upcxx/examples directory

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