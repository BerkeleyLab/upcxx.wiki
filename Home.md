# UPC++ Version 1.0

### NEWS:

**September 26, 2018**: We are proud to
[announce](https://groups.google.com/d/msg/upcxx/TBD)
a new release of the UPC++ implementation (v2018.9.0), with accompanying
updates to the Specification and Programmer's Guide.

### Current Downloads:

* [**UPC++ Implementation, v2018.9.0**](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-2018.9.0.tar.gz)
  (tar.gz)
     * Contains everything you need to start using UPC++ on supported platforms
       (currently x86_64 Linux, ppc64le Linux, macOS and Cray XC)
     * Installation automatically downloads the GASNet-EX communication library
       (internet connection required)
     * Note this initial release has not yet been tuned for performance and
       some specified features remain unimplemented
     * Includes all of the documents below
     * See [README.md (includes ChangeLog)](../wiki/README) and [INSTALL.md](../wiki/INSTALL) 
* [**UPC++ Programmer's Guide v2018.9.0**](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-guide-2018.9.0.pdf)
  (PDF)
     * A gentle introduction to UPC++ with examples and descriptions.
* [**UPC++ Specification, v1.0 Draft 8**](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-spec-V1.0-Draft8.pdf)
  (PDF)
     * Formal specification of the UPC++ library interface.

### Previous Releases:

* **v2018.3.2**:
[[Implementation]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-2018.3.2.tar.gz)
[[Guide]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-guide-2018.3.0.pdf)
[[Specification]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-spec-V1.0-Draft6.pdf)
[[Announcement]](https://groups.google.com/d/msg/upcxx/vsFEH88o5TI/2yElfQSeBAAJ)
* **v2018.1.0**:
[[Implementation]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-2018.1.0.tar.gz)
[[Guide]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-guide-2018.1.0.pdf)
[[Specification]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-spec-V1.0-Draft5.pdf)
[[Announcement]](https://groups.google.com/d/msg/upcxx/TSrsU5y0HBc/T67IeSJXAgAJ)
* **v2017.9.0**:
[[Implementation]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-2017.9.0.tar.gz)
[[Guide]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-guide-2017.9.0.pdf)
[[Specification]](https://bitbucket.org/upcxx/upcxx/downloads/upcxx-spec-V1.0-Draft4.pdf)
[[Announcement]](https://groups.google.com/d/msg/upcxx/51ruVG-1eG8/Q9oPmMXCBAAJ)


### [Publications](../wiki/Publications)

* Includes archival versions of the Programmer's Guide and Specification suitable for citation.

### Overview

UPC++ is a high-productivity Partitioned Global Address Space (PGAS)
communication library designed to interoperate smoothly and efficiently with
MPI, OpenMP, CUDA and AMTs.
It leverages GASNet-EX to deliver lower-overhead, fine-grained communication,
including Remote Memory Access (RMA) and Remote Procedure Call (RPC).
 
UPC++ is also a sounding board for new ideas that may be incorporated in C++20
and beyond, or influence the direction of the efforts.

### Design Philosophy

UPC++ exposes a PGAS memory model, including one-sided communication (RMA and RPC).
However, there are departures from the approaches taken by some predecessors such as UPC.
These changes reflect a design philosophy that encourages the UPC++ programmer to directly express what can be implemented efficiently (ie without a need for parallel compiler analysis).

1. Most operations are non-blocking, and the powerful synchronization mechanisms encourage applications to design for aggressive asynchrony.

1. All communication is explicit - there is no implicit data motion.

1. UPC++ encourages the use of scalable data-structures and avoids non-scalable
library features. 

### What Features Comprise UPC++?

1. *RMA*. UPC++ provides asynchronous one-sided communication (Remote Memory
Access, a.k.a. Put and Get) for movement of data among processes.

1. *RPC*. UPC++ provides asynchronous Remote Procedure Call for running code
(including C++ lambdas) on other processes.

1. *Futures, promises and continuations*. Futures are central to handling
asynchronous operation of RMA and RPC. Futures are free-standing in that they do
not depend on other parts of the library. UPC++ uses a continuation-based model
to express task dependencies. 

1. *Progress guarantees*. Because UPC++ has no internal service threads, the
library makes progress only when a core enters an active UPC++ call.  However,
the "persona" concept makes writing progress threads simple.

1. *Remote atomics* use the C++11 memory model and an abstraction that enables
efficient offload where hardware support is available.

1. *Distributed objects*. UPC++ enables construction of a scalable distributed
object from any C++ object type, with one instance on each rank of a team. RPC
can be used to access remote instances.

1. *View-based Serialization*. UPC++ introduces a mechanism for efficiently
passing large and/or complicated data arguments to RPCs.

1. *Non-contiguous RMA*. UPC++ provides functions for non-contiguous data
transfers directly on shared memory, for example to efficiently copy or
transpose sections of N-dimension dense arrays.

1. *Teams* represent ordered sets of processes, and are similar to MPI_Group.
Teams play a role in collective communication. Initially we support barrier,
broadcast and reductions, including abstractions to enable offload of reductions
supported in hardware.  Other collective operations will be added over time.

1. *Memory kinds*. UPC++ will support global operations on memory with different
kinds of access methods or performance properties, such as GPUs, HBM, NUMA and
NVRAM, while providing a uniform interface for transfers between such memories.
[Not yet implemented]

A [comparison to the feature set of UPC++ v0.1](../wiki/VS01) is also available.

### Implementation Status

The current release of UPC++ v1.0 implements a majority of the
[Specification](docs/spec.pdf) (see ChangeLog section of the
[README](../wiki/README) for more detailed status).

### Contact Info
* [UPC++ Support Forum](https://groups.google.com/forum/#!forum/upcxx) ([email](mailto:upcxx@googlegroups.com)) - Best place to ask questions or browse prior discussions
* [UPC++ Issue Tracker](https://bitbucket.org/berkeleylab/upcxx/issues?status=new&status=open) - Bug reporting, feature requests, etc
