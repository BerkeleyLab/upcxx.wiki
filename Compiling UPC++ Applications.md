#### 1. Include <upcxx.h> in your code 
```
#!c++
#include <upcxx.h>
```

#### 2. Add UPC++ compiler/linker flags when compiling and linking a UPC++ application program

##### 2.1. load the UPC++ flags into your environment variables 

```
#!sh
source $upcxx_install/bin/upcxx_var.sh
env | grep UPCXX  ## you should see UPCXX_CXXFLAGS, UPCXX_LDFLAGS and UPCXX_LDLIBS defined
```

For example, on Linux systems with GASNet and MPI-conduit:
```
#!sh
mpicxx ${UPCXX_CXXFLAGS} upcxx/examples/basic/hello.cpp ${UPCXX_LDLIBS}
```

On Cray systems:
```
#!sh
CC ${UPCXX_CXXFLAGS} upcxx/examples/basic/hello.cpp ${UPCXX_LDLIBS}
```

##### 2.2. Include "upcxx_install/include/upcxx.mak" in the Makefile of your upcxx app.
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
