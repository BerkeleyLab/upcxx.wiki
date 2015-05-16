### Obtain the GASNet source code patched for UPC++ ###

* Download the source tar ball from [gasnet.lbl.gov](http://gasnet.lbl.gov/#download).  It is highly recommended to disable the PSHM Barrier feature in GASNet because it may cause ***deadlocks*** in UPC++ applications. Here is [why and how to apply the patch](https://bitbucket.org/upcxx/upcxx/wiki/Why%20need%20a%20patched%20version%20of%20GASNet%20for%20UPC++).

```
#!sh
     tar zxvf GASNet-1.24.0.tar.gz 
```
 
Suppose ***gasnet_src*** is the path to the GASNet source code, ***gasnet_build*** is the directory for compiling GASNet and ***gasnet_install*** is the path where GASNet will be installed.  

### Optional: generate the configure script if it's not already in the source directory ###
```
#!sh
     cd gasnet_src
     ./Bootstrap
```

### Optional: create symbolic links for cross-configure helper scripts if you need to cross-compile GASNet ###
```
#!sh
     ln -s other/contrib/cross-configure-bgq .           # for BG/Q
     ln -s other/contrib/cross-configure-crayxe-linux .  # for Cray XE or XK 
     ln -s other/contrib/cross-configure-crayxc-linux .  # for Cray XC
     ln -s other/contrib/cross-configure-intel-mic .     # for Intel MIC
```
Please see http://upc.lbl.gov/download/berkeley_upc-2.18.0/docs/README.crosscompile for more info about cross-compiling Berkeley UPC and GASnet

### Configure GASNet in an empty build directory ###
```
#!sh
     cd ..  # back to the top dir
     mkdir gasnet_build
     cd gasnet_build
     ../gasnet_src/configure --prefix=/path/to/gasnet_install CC=my_C_compiler CXX=my_C++_compiler
```
Different platforms and software environments may require using different GASNet configure options.  And here are some ***examples*** for common platforms:

* Linux with Intel compilers 
```
#!sh
../gasnet_src/configure --prefix=$HOME/gasent_install --disable-aligned-segments CC=icc CXX=icpc
## "--disable-aligned-segments" is generally needed for Linux systems.
```

* Mac with Clang/LLVM compilers and MPICH for the mpi-conduit
```
#!sh
../gasnet_src/configure --prefix=/$HOME/gasnet_install CC=clang CXX=clang++ MPI_CC=mpicc MPI_CFLAGS=-I$HOME/mpich2-1.5_install/include MPI_LIBS="-L$HOME/mpich2-1.5_install/lib -lpmpich -lmpich -lopa -lmpl -lpthread"
## The MPI flags are not needed if you don't use mpi-conduit or configure can pick them up by itself.
## If you plan to use mpi-conduit, MPICH (or other MPI implemenation) needs to be installed first.
```

* NERSC Edison (Cray XC30)
```
#!sh
../gasnet_src/cross-configure-crayxc-linux --prefix=$HOME/gasnet_install
## the cross-configure usually sets all options automatically since it's customized for the platform.
```

* NERSC Hopper (Cray XE6)
```
#!sh
../gasnet_src/cross-configure-crayxe-linux --prefix=$HOME/gasnet_install
```

* ALCF Mira/Vesta (IBM BG/Q)
```
#!sh
../gasnet_src/cross-configure-bgq --prefix=$HOME/gasnet_install
```

Please see http://gasnet.lbl.gov/dist/README for complete info about GASNet.

### Build GASNet ###
```
#!sh
     make
     make install
```

### Check the GASNet Installation ###
* go to *gasnet_install* and see if the header and library files are installed
* go to *gasnet_build/xxx-conduit* and try to build and run tests   
```
#!sh
     ## build all the GASNet tests in a given mode
     make tests-seq  # or make tests-par  
   
     ## run all the GASNet tests in a given mode  
     make run-tests-seq  # or make run-tests-par   
```