# UPC++ Version 1.0

### NEWS:

**July 26-27, 2023**: [Interactive online PGAS tutorial](https://go.lbl.gov/cuf23)

* Register now to join us for this free online introduction to Chapel, UPC++ and Coarray Fortran!

**March 31, 2023**: A new UPC++ 2023.3.0 release is now available for download!

* Notably adds experimental support for a new `ze_device` memory kind for Intel GPUs using oneAPI Level Zero

**Feb 16, 2023**: [UPC++ Users BOF](https://go.lbl.gov/upcxx-bof23): Slides are now available from this virtual event!

**Oct 2022**: [20th Anniversary of GASNet!](https://doi.org/10.25344/S4BP4G)

* The GASNet communication layer that underpins UPC++ is proudly celebrating 20 years of providing high-quality/high-performance middleware for alternative HPC programming models. 
For more information, see [this coverage in HPCWire](https://doi.org/10.25344/S4BP4G).

**Jun 4, 2022**: [NWChemEx](https://www.hpcwire.com/2021/04/29/nwchemex-computational-chemistry-code-for-the-exascale-era/) Integration

* The exascale successor to the widely used NWChem computational chemistry library now includes [support for UPC++-based communication](https://go.lbl.gov/tamm-upcxx) in their critical Tensor Algebra for Many-body Methods (TAMM) module!

A [UPC++ Training site](https://upcxx.lbl.gov/training) is now available, including video tutorials!

------------

### Latest Stable Downloads:

* [**UPC++ Implementation 2023.3.0**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2023.3.0.tar.gz) (tar.gz)
     * Contains everything you need to start using UPC++ on supported platforms
     * **Note:** Usage information for public installs of UPC\+\+ at certain computing centers
       is available [online](https://upcxx.lbl.gov/wiki/docs/site-docs.md).
     * Includes all of the documentation
     * See [README.md](../wiki/README), [ChangeLog.md](../wiki/ChangeLog), and [INSTALL.md](../wiki/INSTALL) 
* [**UPC++ Programmer's Guide**](https://upcxx.lbl.gov/docs/html/guide.html) (online)
     * A gentle introduction to UPC++ with examples and descriptions.
     * Also available in [PDF format](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2023.3.0.pdf)
* [**UPC++ Specification**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2023.3.0.pdf) (PDF)
     * Formal specification of the UPC++ library interface.
* [**UPC++ Extras**](https://bitbucket.org/berkeleylab/upcxx-extras) (Repo)
     * Optional extensions, including a `dist_array` class template for scalable distributed arrays
     * Extended example codes and tutorial materials

### [Training Materials](../wiki/Training)

* Learning to use the library

### [Publications](../wiki/Publications)

* Includes Pagoda group publications and citation information for the documentation.

### [User Testimonials](../wiki/Testimonials)

* See what real users have to say about UPC++!

### Overview

UPC++ is a C++ library that supports Partitioned Global Address Space (PGAS) programming, and is designed to interoperate smoothly and efficiently with MPI, OpenMP, C++/POSIX threads, CUDA, ROCm/HIP, oneAPI and other HPC frameworks. It leverages [GASNet-EX](https://gasnet.lbl.gov/) to deliver low-overhead, fine-grained communication, including Remote Memory Access (RMA) and Remote Procedure Call (RPC). 

### Design Philosophy

UPC++ exposes a PGAS memory model, including one-sided communication (RMA and RPC). However, there are departures from the approaches taken by some predecessors such as UPC. These changes reflect a design philosophy that encourages the UPC++ programmer to directly express what can be implemented efficiently (ie without a need for parallel compiler analysis).

1. Most operations are non-blocking, and the powerful synchronization mechanisms encourage applications to design for aggressive asynchrony.

1. All communication is explicit - there is no implicit data motion.

1. UPC++ encourages the use of scalable data-structures and avoids non-scalable library features. 

### What Features Comprise UPC++?

* **RMA**. UPC++ provides asynchronous one-sided communication (Remote Memory Access, a.k.a. Put and Get) for movement of data among processes.

* **RPC**. UPC++ provides asynchronous Remote Procedure Call for running code (including C++ lambdas) on other processes.

* **Futures, promises and continuations**. Futures are central to handling asynchronous operation of RMA and RPC. UPC++ uses a continuation-based model to express task dependencies. 

* **Global pointers and memory kinds**.
  UPC++ provides uniform interfaces for RMA transfers among host and device memories,
  including acceleration of GPU memory transfers via RDMA offload on compatible hardware.
  Future releases will continue to refine this capability.

* **Remote atomics** use an abstraction that enables efficient offload where hardware support is available.

* **Distributed objects**. UPC++ enables construction of a scalable distributed object from any C++ object type, with one instance on each rank of a team. RPC can be used to access remote instances.

* **Serialization**. UPC++ introduces several complementary mechanisms for efficiently passing large and/or complicated data arguments to RPCs.

* **Non-contiguous RMA**. UPC++ provides functions for non-contiguous RMA data transfers to/from arrays in shared memory, for example to efficiently copy or transpose sections of N-dimension dense arrays.

* **Teams** represent ordered sets of processes and play a role in collective communication. Currently we support barrier, broadcast and reductions, including abstractions to enable offload of reductions supported in hardware.

* **Progress guarantees**. Because UPC++ has no internal service threads, the library makes progress only when a core enters an active UPC++ call.  However, the "persona" concept makes writing progress threads simple.

A [comparison to the feature set of UPC++ v0.1](../wiki/VS01) is also available.

### Related Links:

Notable applications/kernels/frameworks using UPC++:

* [HipMer](https://go.lbl.gov/hipmer) and [MetaHipMer 2](https://go.lbl.gov/mhm2): Extreme-Scale De Novo Genome Assemblers, developed by the ECP [ExaBiome Project](https://go.lbl.gov/exabiome/)
* [SIMCoV](https://github.com/AdaptiveComputationLab/simcov): 3-D agent-based cellular-level model of COVID-19 viral progression in human lungs ([press release](https://cs.lbl.gov/news-media/news/2022/simcov-models-cell-by-cell-spread-of-respiratory-infections/))
* [NWChemEx](https://www.exascaleproject.org/research-project/nwchemex/): The [exascale successor to the widely used NWChem computational chemistry library](https://www.hpcwire.com/2021/04/29/nwchemex-computational-chemistry-code-for-the-exascale-era/) now includes support for [support for UPC++-based communication](https://go.lbl.gov/tamm-upcxx) in their critical Tensor Algebra for Many-body Methods (TAMM) module.
* [symPACK](https://go.lbl.gov/symPACK): A sparse symmetric matrix direct linear solver
* [mel-upx](https://github.com/Exa-Graph/mel-upx): Implements half-approximate graph matching ([BoF slides](https://drive.google.com/file/d/19Qza3HKdh-svkrJBZOKUuiPh9lmfVEqT)), developed by the ECP [ExaGraph Co-Design Center](https://sites.google.com/lbl.gov/exagraph/). 
* [SWE-UPC++/Pond](https://escholarship.org/uc/item/62x6w6b7): Shallow Water Equations for tsunami simulation, using the [UPC++ Actor Library](https://github.com/TUM-I5/Actor-UPCXX)
* [Berkeley Container Library (BCL)](https://github.com/berkeley-container-library/bcl): A cross-platform C++ library of distributed data structures, with backends for GASNet-EX and UPC++
* [UPC++ DepSpawn](https://github.com/UDC-GAC/upcxx_depspawn): A data-driven tasking library for distributed-memory systems following a PGAS approach
* [ConvergentMatrix](https://github.com/swfrench/convergent-matrix): A dense matrix abstraction for distributed-memory HPC platforms, used to implement the SEMUCB-WM1 tomographic model.

Other related software:

* [upcxx-extras](https://bitbucket.org/berkeleylab/upcxx-extras): UPC++ extra examples and optional extensions 
* [upcxx-utils](https://bitbucket.org/berkeleylab/upcxx-utils/): Set of utilities layered over UPC++, authored by the HipMer group
* [Berkeley UPC](https://upc.lbl.gov): Supports hybrid UPC/UPC++ applications
* [GASNet-EX](https://gasnet.lbl.gov): The portable, high-performance communication runtime used by UPC++
* [MRG8](https://github.com/kenmiura/mrg8): An efficient, high-period PRNG with skip-ahead, designed for exascale HPC

### Acknowledgments:

UPC++ is developed and maintained by the [Pagoda Project](https://go.lbl.gov/pagoda) in the [CLaSS Group](https://go.lbl.gov/class) at Lawrence Berkeley National Laboratory (LBNL), and is funded primarily by the [Exascale Computing Project](https://www.exascaleproject.org/research-project/pagoda-upc-gasnet/) (17-SC-20-SC), a collaborative effort of the U.S. Department of Energy Office of Science and the National Nuclear Security Administration.

### Previous Releases:

* **2022.9.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2022.9.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2022.9.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2022.9.0.pdf) [[Announcement]](https://go.lbl.gov/upcxx-2022_9_0)
* **2022.3.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2022.3.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2022.3.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2022.3.0.pdf) [[Announcement]](https://go.lbl.gov/upcxx-2022_3_0)
* **2021.9.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2021.9.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2021.9.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2021.9.0.pdf) [[Announcement]](https://go.lbl.gov/upcxx-2021_9_0)
* **2021.3.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2021.3.0.tar.gz) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2021.3.0.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/M2-YmvxC1yw)
* **2020.11.0**: [[Implementation (memory kinds prototype)]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2020.11.0-memory_kinds_prototype.tar.gz) [[Specification (draft)]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.11.0-draft.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/HRq2DyCzEOU)
* **2020.10.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2020.10.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2020.10.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.10.0.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/4X3A_8wosZc)
* **2020.3.2**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2020.3.2.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2020.3.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.3.0.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/rtqXsg_8EX0)
* **2020.3.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2020.3.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2020.3.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.3.0.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/FcFYDUK0jeU/m/I4IKbtv7AAAJ)
* **2019.9.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2019.9.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2019.9.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2019.9.0.pdf) [[Announcement]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/CAjc35EuhHY)
* **2019.3.2**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2019.3.2.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2019.3.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-V1.0-Draft10.pdf) [[Announcement 1]](https://groups.google.com/g/upcxx/c/rcCQm3rzZwQ/m/YB56LDtaAwAJ) [[Announcement 2]](https://groups.google.com/a/lbl.gov/g/upcxx-announce/c/bUmqlfMeTkk)
* **2018.9.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2018.9.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2018.9.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-V1.0-Draft8.pdf) [[Announcement]](https://groups.google.com/g/upcxx/c/se7-WbUZR-s/m/gO3iF933GwAJ)
* **2018.3.2**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2018.3.2.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2018.3.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-V1.0-Draft6.pdf) [[Announcement]](https://groups.google.com/g/upcxx/c/vsFEH88o5TI/m/2yElfQSeBAAJ)
* **2018.1.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2018.1.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2018.1.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-V1.0-Draft5.pdf) [[Announcement]](https://groups.google.com/g/upcxx/c/TSrsU5y0HBc/m/T67IeSJXAgAJ)
* **2017.9.0**: [[Implementation]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2017.9.0.tar.gz) [[Guide]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2017.9.0.pdf) [[Specification]](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-V1.0-Draft4.pdf) [[Announcement]](https://groups.google.com/g/upcxx/c/51ruVG-1eG8/m/Q9oPmMXCBAAJ)

### Contact Info
* [UPC++ Support Forum](https://groups.google.com/g/upcxx) ([email](mailto:upcxx@googlegroups.com)) - Best place to ask questions or browse prior discussions
* [UPC++ Issue Tracker](https://upcxx-bugs.lbl.gov) - Bug reporting, feature requests, etc
    - NOTE: Issue tracker may be unavailable outside business hours due to an ongoing server problem
* [Staff email](mailto:pagoda@lbl.gov) - for private communication or non-technical questions
