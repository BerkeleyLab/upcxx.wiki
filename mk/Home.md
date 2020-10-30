# UPC++ Memory Kinds Prototype

This page is devoted to the "memory\_kinds" feature branch of UPC++, intended
only for use by developers with an interest in the memory kinds feature for
CUDA GPU hardware.  Other developers should consider use of the latest stable
release, available from the main [UPC++ wiki page](../../wiki/Home).

This is a **prototype** release of UPC++ demonstrating the new GPUDirect RDMA (GDR)
native implementation of memory kinds for NVIDIA-branded CUDA devices with
Mellanox-branded InfiniBand network adapters.  More information on the features
and requirements associated with this prototype release is given in the
[ChangeLog.md](../../wiki/mk/ChangeLog).


### Memory Kinds Prototype Downloads:

* [**UPC++ Implementation 2020.11.0 Memory Kinds Prototype**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-2020.11.0-memory_kinds_prototype.tar.gz) (tar.gz)
     * Contains everything you need to start using UPC++ on supported platforms
     * **Note:** Usage information for public installs of UPC\+\+ at certain computing centers
       is available [online](https://upcxx.lbl.gov/wiki/docs/site-docs.md).
     * Includes all of the documentation
     * See [README.md](../../wiki/mk/README), [ChangeLog.md](../../wiki/mk/ChangeLog), and [INSTALL.md](../../wiki/mk/INSTALL)
* [**UPC++ Programmer's Guide, Revision 2020.10.0**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2020.10.0.pdf) (PDF)
     * This document is unchanged from the 2020.10.0 stable release
     * A gentle introduction to UPC++ with examples and descriptions.
     * Also available online as a [single HTML page](https://upcxx.lbl.gov/docs/html/guide.html)
* [**UPC++ Specification, Revision 2020.11.0-draft**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.11.0-draft.pdf) (PDF)
     * Draft formal specification of the UPC++ library interface.
     * Includes some minor changes to memory kinds, relative to the 2020.10.0 specification


----------------------------------

### Performance comparison of GPU-to-GPU `upcxx::copy` between two nodes of [ORNL Summit](https://www.olcf.ornl.gov/olcf-resources/compute-systems/summit/) over single-rail EDR InfiniBand

![mk-summit-flood-ggg.jpg](mk-summit-flood-ggg.jpg)

----------------------------------

### Contact Info

We encourage users of this prototype to provide feedback (both positive and negative)
through our usual channels.

* [UPC++ Support Forum](https://groups.google.com/forum/#!forum/upcxx) ([email](mailto:upcxx@googlegroups.com)) - Best place to ask questions or browse prior discussions
* [UPC++ Issue Tracker](https://upcxx-bugs.lbl.gov) - Bug reporting, feature requests, etc
* [Staff email](mailto:pagoda@lbl.gov) - for private communication or non-technical questions
