#### 1. Include <upcxx.h> in your code 
```
#!c++
#include <upcxx.h>
```

#### 2. Include "upcxx_install/include/upcxx.mak" in the Makefile of your upcxx app.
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

