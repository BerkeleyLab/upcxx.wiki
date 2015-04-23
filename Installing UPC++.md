###  0. Prerequisite tools and packages ###
* C and C\+\+ compilers, such as gcc/g\+\+, clang/clang\+\+, icc/icpc, xlc/xlC, cc/CC 
* GNU make and autotools (autoconf, automake and libtool)
* Optional: MPI (e.g., MPICH or Open MPI) if you want to use the mpi-conduit in GASNet
* Optional: [doxygen](http://www.stack.nl/~dimitri/doxygen/) if you want to build the documentation

###  1. Obtain the upcxx source code from the git repo ###
If you're a first-time user, here is a general tutorial about how to clone a git repo from Bitbucket: [link](https://confluence.atlassian.com/display/BITBUCKET/Clone+Your+Git+Repo+and+Add+Source+Files)

For example, 
```
#!sh
     git clone git@bitbucket.org:upcxx/upcxx.git  
```
or
```
#!sh
     git clone https://bitbucket.org/upcxx/upcxx.git
```


### 2. If your system doesn't have GASNet or Berkeley UPC installed, please install GASNet first (or Berkeley UPC if you want both) ###

Please see [GASNet Readme](http://gasnet.lbl.gov/dist/README), [Berkeley UPC docs](http://upc.lbl.gov/docs/), and the [tips here](https://bitbucket.org/upcxx/upcxx/wiki/GASNet%20Installation). 

A simple way to find out if you have Berkeley UPC (BUPC) installed is to run "which upcc".  You can load BUPC into your environment on NERSC systems by "module load bupc".

```
#!sh
module load bupc
which upcc
/usr/common/ftg/upc/2.20.0/PrgEnv-intel-5.2.40-15.0.1.133/runtime/inst/bin/upcc

For this example, 
"/usr/common/ftg/upc/2.20.0/PrgEnv-intel-5.2.40-15.0.1.133/runtime/inst/opt/include/aries-conduit/aries-seq.mak"
is the file name that you should provide to UPC++ configure argument "--with-gasnet".  
And please replace "aries" to other conduit names available in GASNet and replace the path to GASNet with 
the one on your system.
```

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
../upcxx/configure --with-gasnet=$gasnet_install_path/include/mpi-conduit/mpi-seq.mak --prefix=$HOME/upcxx_install CC=clang CXX=mpicxx
```

* NERSC Edison (Cray XC30) with default Intel compilers and GASNet aries-conduit
```
#!sh
 ../upcxx/configure --with-gasnet=$gasnet_install_path/include/aries-conduit/aries-seq.mak --prefix=$HOME/upcxx_install CC=cc CXX=CC
```
* NERSC Hopper (Cray XE6) with Intel compilers and GASNet gemini-conduit
```
#!sh
 module swap PrgEnv-pgi PrgEnv-intel ## Intel compilers are recommended
 ../upcxx/configure --with-gasnet=$gasnet_install_path/include/gemini-conduit/gemini-seq.mak --prefix=$HOME/upcxx_install --disable-shared CC=cc CXX=CC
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
