### ** *2016-11-1: UPC++ Transition Period...* ** ###

Due to the arrival of new funding and a restructuring of the development team, for the next few months UPC++ will be undergoing a transition phase. During this time the code will be refactored substantially to support some enhancements and new features that we are really excited about. As a consequence, development of the main repository will be frozen with respect to outside contributions (write access to the repository will be universally repealed). The standing repository will remain available in a read-only state indefinitely.

Upon the unveiling of the new repository, users may encounter some degree of backward-incompatability. Large parts of the UPC++ "core" are undergoing upheaval, and so many facets of the API may be deprecated. For most of those we will try to maintain a functional implementation against the newer API. Though 100% coverage will not be guaranteed, we are hopeful for something closer to 90%. As for non-core functionality (e.g. the "upcxx-arrays" extension), initial support will be utterly lacking until some later date.

New features under consideration for UPC++:

* Better support for threading, especially thread specialization for handling remotely invoked tasks concurrently with ongoing local compute in a synchronization free manner.
* Remote atomics (compare-and-swap, fetch-add, etc.)
* Teams (subsets of ranks).
* Improved remote strided and indexed data access.

Core enhancements invoking deprecation:

* Deprecation of `upcxx::async` to support a more general notion of shipping lambdas.
* Deprecation of `upcxx::event` in favor of proper `future's` for organizing asynchrony.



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

#### If you have questions or suggestions about UPC\+\+, or would like to contribute to UPC\+\+, please contact *upcxx@googlegroups.com*. ####