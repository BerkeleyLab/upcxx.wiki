#### 1. Include <upcxx.h> in your code 
```
#!c++
#include <upcxx.h>
```

#### 2. Add UPC++ compiler/linker flags when compiling and linking a UPC++ application program
You can get the required UPC++ compiler/linker flags by one of the following three methods:
(Note: you need the latest version of the UPC++ "develop" branch to get these features.)

2.1. use the "upc++" compiler driver (wrapper) to compile and link your code. upc++ is installed in $upcxx_install/bin.  You may add it to your PATH by "source $upcxx_install/bin/upcxx_var.sh".  Please replace "$upcxx_install" with the path where UPC++ is installed on your system.
```
#!sh
source $upcxx_install/bin/upcxx_var.sh  ## this will add $upcxx_install/bin in your PATH
upc++ -c hello.cpp  ## compile hello.cpp to hello.o
upc++ hello.cpp     ## compile hello.cpp and link it to a.out
upc++ -show         ## print the command line that upc++ would execute
upc++ -h            ## print the help message
```

2.2. load the UPC++ flags into your environment variables 
```
#!sh
source $upcxx_install/bin/upcxx_var.sh
env | grep UPCXX  ## you should see UPCXX_CXXFLAGS, UPCXX_LDFLAGS and UPCXX_LDLIBS defined
```

UPCXX_CXXFLAGS is the compiler flags for compiling a UPC++ source file to a ".o" file.  UPCXX_LDFLAGS is the linker flags for linking UPC++ object files together to an executable.  UPCXX_LDLIBS are the libraries that you should link with your application to generate the final executable, otherwise, you would get a bunch of "undefined references" kind of errors from the linker.
 
For example, on Linux systems with GASNet and MPI-conduit (replace mpicxx with the corresponding C++ compiler on your system):
```
#!sh
## Compile hello.cpp to hello.o
mpicxx ${UPCXX_CXXFLAGS} -c upcxx/examples/basic/hello.cpp

## Link hello.o with libraries to get hello executable
mpicxx ${UPCXX_LDFLAGS} -o hello hello.o ${UPCXX_LDLIBS}

## Combine the compilation and linking steps
mpicxx ${UPCXX_CXXFLAGS} ${UPCXX_LDFLAGS} -o hello upcxx/examples/basic/hello.cpp ${UPCXX_LDLIBS}
```

On Cray systems (e.g., NERSC Edison and Hopper), replace "mpicxx" with "CC" in the above commands.

2.3. Include "$upcxx_install/include/upcxx.mak" in the Makefile of your upcxx app.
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
