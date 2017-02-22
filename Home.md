# THIS WIKI WAS CLONED FROM "OLD" REPO ON 2017-01-18 #

### ** *2016-11-1: UPC++ Transition Period...* ** ###

Due to the arrival of new funding and a restructuring of the development team, for the next few months UPC++ will be undergoing a transition phase. During this time the code will be refactored substantially to support some enhancements and new and exciting features. As a consequence, development of the main repository will be frozen with respect to outside contributions (write access to the repository will be universally repealed). The standing repository will remain available in a read-only state indefinitely.
Please contact us (addresses at bottom of this page) if you have plans to work with your own enhancements to UPC++ during the transition period.

Upon the unveiling of the new repository, users may encounter some degree of backward-incompatability. Parts of the UPC++ "core" API will change, and some parts may be deprecated. For most of those we will try to maintain a functional implementation against the newer API.  As for non-core functionality (e.g. the "upcxx-arrays" extension), initial support will be lacking until some later date. Contact us if you have special needs.

New features under consideration:

* Improved support for threading, especially thread specialization for handling remotely invoked tasks concurrently with ongoing local compute in a synchronization free manner.
* Remote atomics (compare-and-swap, fetch-add, etc.)
* Teams (subsets of ranks).
* Improved strided and indexed remote data access.


Stay tuned!

** *...end of transition announcement.* **

### How to use UPC\+\+ ###

* [Installing UPC++](https://bitbucket.org/upcxx/upcxx/wiki/Installing%20UPC++) 
* [Compiling UPC++ applications](https://bitbucket.org/upcxx/upcxx/wiki/Compiling%20UPC++%20Applications)
* [Running UPC++ applications](https://bitbucket.org/upcxx/upcxx/wiki/Running%20UPC++%20Applications)
* [A tutorial of writing UPC++ applications](https://bitbucket.org/upcxx/upcxx/wiki/Tutorial) 

### UPC++ Application Examples ###
* [Embree](https://github.com/mbdriscoll/embree/tree/upcxx): ray tracing kernels 
* [Convergent Matrix](https://github.com/swfrench/convergent-matrix): a dense matrix abstraction for distributed-memory HPC platforms, supporting matrix assembly via asynchronous commutative update operations. 
* [miniGMG](https://bitbucket.org/upcxx/minigmg): a geometric multigrid mini-benchmark  
* GUPS, sample sort, 2-D FFT, dense matrix-matrix multiplication (SUMMA), LULESH ([in upcxx/examples](https://bitbucket.org/upcxx/upcxx/src/b122d9d77b4a7a2130cc78489d0140d8a54906ba/examples/?at=master)) 
* NPB CG and MG, merge sort, knapsack, stencil (require [upcxx-arrays](https://bitbucket.org/upcxx/upcxx-arrays) extension)
* oughtred: a distributed-memory path-tracer
* [HPGMG-FV](https://bitbucket.org/upcxx/hpgmg/branch/hpgmg-upcxx): High-performance Geometric Multigrid
* [parSRA](http://sourceforge.net/projects/parsra/): a framework to execute short read aligners on compute clusters. 
* [BoxLib](https://github.com/BoxLib-Codes/BoxLib): Block-Structured AMR Framework
* [symPACK](http://www.sympack.org): solver for sparse symmetric matrices

### UPC++ Publications ###
* <https://bitbucket.org/upcxx/upcxx/wiki/Publications>

### Related Projects ###
* UPC++ Multidimensional Arrays: <https://bitbucket.org/upcxx/upcxx-arrays>
* UPC++ Distributed Arrays: <https://bitbucket.org/upcxx/upcxx-darrays>
* Habanero-UPC++: <http://habanero-rice.github.io/habanero-upc> 

#### If you have questions or suggestions about UPC\+\+, or would like to contribute to UPC\+\+, please use our public users list *upcxx@googlegroups.com*, archived [here](https://groups.google.com/forum/#!forum/upcxx).####
#### To reach our team privately, contact *pagoda@lbl.gov*. ####