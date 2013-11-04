## Obtain the GASNet source code ##

* Download the source tar ball from the GASNet website: http://gasnet.lbl.gov/
```
#!sh
     tar zxvf GASNet.tar.gz
```
* Checkout (clone) the repo from Bitbucket: https://bitbucket.org/berkeleylab/gasnet
```
#!sh
     git clone git@bitbucket.org:berkeleylab/gasnet.git
```
 
Suppose ***gasnet_src*** is the path to the GASNet source code, ***gasnet_build*** is the directory for compiling GASNet and ***gasnet_install*** is the path where GASNet will be installed.


## Bootstrap to create the configure script if it's not already in the source dir ##
```
#!sh
     cd gasnet_src
     ./Bootstrap
```

## Optional: create symbolic links for cross-configure helper scripts if you need to cross-compile GASNet ##
```
#!sh
     ln -s other/contrib/cross-configure-bgq .           # for BG/Q
     ln -s other/contrib/cross-configure-crayxe-linux .  # for Cray XE or XK 
     ln -s other/contrib/cross-configure-crayxc-linux .  # for Cray XC
     ln -s other/contrib/cross-configure-intel-mic .     # for Intel MIC
```
Please see http://upc.lbl.gov/download/berkeley_upc-2.18.0/docs/README.crosscompile for more info about cross-compiling Berkeley UPC and GASnet

## Configure GASNet in an empty build directory ##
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
~/gasnet_src/configure --prefix=$HOME/gasent_install --disable-aligned-segments CC=icc CXX=icpc
## "--disable-aligned-segments" is generally needed for Linux systems.
```

* Mac with Clang/LLVM compilers
```
#!sh
../gasnet_src/configure --prefix=/$HOME/gasnet_install CC=clang CXX=clang++ MPI_CC=mpicc MPI_CFLAGS=-I/Users/yzheng/work/mpich2-1.5_install/include MPI_LIBS="-L/Users/yzheng/work/mpich2-1.5_install/lib -lpmpich -lmpich -lopa -lmpl -lpthread"
```

* NERSC Edison (Cray XC30)

* NERSC Hopper (Cray XE6)

* ALCF Mira/Vesta (IBM BG/Q)

Please see http://gasnet.lbl.gov/dist/README for complete info about GASNet.

## Build GASNet ##
```
#!sh
     make
     make install
```

## Check GASNet Installation ##