###  0. Prerequisite tools and packages ###
* C and C\+\+ compilers, such as gcc/g\+\+, clang/clang\+\+, icc/icpc, xlc/xlC, cc/CC 
* GNU make and autotools (autoconf, automake and libtool)
* Python and BASH
* Optional: MPI (e.g., [MPICH](https://www.mpich.org/downloads/) or [OpenMPI](http://www.open-mpi.org/)) if you want to use the mpi-conduit of GASNet for multi-process execution
* Optional: [doxygen](http://www.stack.nl/~dimitri/doxygen/) if you want to build the documentation

If your autoconf and automake tools were installed using brew (for instance, on OSX platforms where you don't get these packages as part of the XCode command line tools) you will need to install libtool with brew as well.  The aclocal default path will not find the libtool you already have on your system.  brew will see the existing libtool and name it's tool glibtool and glibtoolize but aclocal will recognize them.

###  1. Obtain the upcxx source code from the git repo ###
If you're a first-time user, here is a general tutorial about how to clone a git repo from Bitbucket: [link](https://confluence.atlassian.com/display/BITBUCKET/Clone+Your+Git+Repo+and+Add+Source+Files)

For example, 
```
#!sh
     
     git clone https://bitbucket.org/upcxx/upcxx.git ## Or git clone git@bitbucket.org:upcxx/upcxx.git
     cd upcxx
     git checkout develop  ## get the latest features from the develop branch
```

Optional: obtain the source code for the UPC++ multidimensional array library, which should be placed in the `include` directory of upcxx:
```
#!sh
     cd include
     git clone https://bitbucket.org/upcxx/upcxx-arrays.git ## Or git clone git@bitbucket.org:upcxx/upcxx-arrays.git
     cd upcxx-arrays
     git checkout develop  ## get the latest features from the develop branch
```

### 2. Install GASNet ###

UPC++ is implemented on top of GASNet.  Please see [Installing GASNet for UPC++](https://bitbucket.org/upcxx/upcxx/wiki/install-instructions/gasnet) for details. 

Your system might already have GASNet if the Berkeley UPC compiler has been installed. A simple way to find out if you have Berkeley UPC (BUPC) installed is to run `which upcc`.  You can load BUPC into your environment on NERSC systems by `module load bupc`.

```
#!sh
which upcc
/opt/install/bupc_2.18.2_clang/bin/upcc

For this example, "/opt/install/bupc_2.18.2_clang/opt/include/mpi-conduit/mpi-seq.mak"
is the file name that you should pass to UPC++ configure argument "--with-gasnet" in the next step.  
And please replace "mpi" to other conduit names available in GASNet and replace the path 
to GASNet with the one on your system.
```

### 3. Configure and build UPC\+\+ ###
Generate the configure script 
``` 
#!sh
cd upcxx
./Bootstrap.sh  ## Or autoreconf -fi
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

Commonly used configure options:

  * `--enable-md-arrays`: build multidimensional array library (you need to have `upcxx-arrays` in `upcxx/include`)
  * `--enable-64bit-global-ptr`: use 64-bit global pointer type; otherwise global pointers may be larger than 64 bits
  * `--enable-short-names`: define `foreach finish teamsplit memberof` for the equivalent macros prefixed by `upcxx_`

Here are some examples for common platforms:

* Mac OS with Clang compilers and GASNet mpi-conduit 
```
#!sh
## mpicxx should use clang++ as the underlying C++ compiler in this case
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=$HOME/upcxx_install CC="clang -g" CXX="mpicxx -g"
```

* Linux with GCC compilers and GASNet mpi-conduit 
```
#!sh
## mpicxx should use g++ as the underlying C++ compiler in this case
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=$HOME/upcxx_install CC="gcc -g" CXX="mpicxx -g"
```

* Linux with Intel compilers and GASNet mpi-conduit 
```
#!sh
## mpicxx should use icpc as the underlying C++ compiler in this case
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=$HOME/upcxx_install CC="icc -g" CXX="mpicxx -g"
```

* NERSC Edison (Cray XC30) and Cori (Cray XC40) with default Intel compilers and GASNet aries-conduit
```
#!sh
 ../upcxx/configure --with-gasnet=$gasnet_install_path/include/aries-conduit/aries-seq.mak --prefix=$HOME/upcxx_install CC=cc CXX=CC
```
* OLCF Titan (Cray XK7) with Intel compilers and GASNet gemini-conduit
```
#!sh
 module swap PrgEnv-pgi PrgEnv-intel ## Intel compilers are recommended
 ../upcxx/cross-configure-crayxe-linux --with-gasnet=$gasnet_install_path/include/gemini-conduit/gemini-seq.mak --prefix=$HOME/upcxx_install 
```

Next is the easy part: make and make install
```
#!sh
make
make install
```

### 4. Check the UPC++ installation
You may run automated testing in the build directory:
``` 
#!sh
cd /path/to/upcxx_build
make check 
```
Note that the default `make check` rule only works for mpi-conduit and smp-conduit.  You may need to customize it for your system environment (e.g., setting `TESTS_ENVIRONMENT`).

If the installation process completes successfully, you should be able to find UPC\+\+ in the install directory.
``` 
#!sh
ls /path/to/upcxx_install
```
UPC\+\+ header files are in `include` and the libraries are in `lib`.  UPC\+\+ complier wrapper `upc++`, environment shell scripts `upcxx_vars.sh` and `upcxx_vars.csh`, and some examples are in `bin`.  