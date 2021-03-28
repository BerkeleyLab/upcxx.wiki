# [UPC++ v1.0](Home) Training Materials

## Recent Events

**Nov 10, 2020**: [UPC++ Tutorial at SC20](https://upcxx.lbl.gov/sc20) - available to registrants for on-demand streaming through May 2021!

## Training Documents

* SC20 UPC++ Tutorial
    - [**Tutorial slides**](pubs/SC20-UPCXX-tutorial-slides.pdf)
    - [**Tutorial video and materials**](https://upcxx.lbl.gov/sc20)

* Self-paced Programmer's Guide:

    - [**UPC++ Programmer's Guide, Revision 2020.10.0**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-guide-2020.10.0.pdf)

* Formal Library Specification:

    - [**UPC++ v1.0 Specification, Revision 2020.10.0**](https://bitbucket.org/berkeleylab/upcxx/downloads/upcxx-spec-2020.10.0.pdf)

* Other Useful Documentation:

    - [**Basic compile and command-line instructions (README)**](README.md)
    - [**Using UPC++ on NERSC cori, OLCF summit, and ALCF theta**](docs/site-docs)
    - [**Debugging UPC++ programs**](docs/debugging.md)
    - [**Mixing UPC++ with MPI**](docs/mpi-hybrid.md)
    - [**Mixing UPC++ with UPC**](docs/upc-hybrid.md)
    - [**Using UPC++ with oversubscribed cores**](docs/oversubscription.md)
    - [**Software change history (ChangeLog)**](ChangeLog.md)
    - [**Implementation-defined behavior**](docs/implementation-defined.md)

* Introductory Research Paper:

    - [**UPC++: A High-Performance Communication Framework for Asynchronous Computation**](pubs/ipdps19-upcxx.pdf)
        * [**Talk slides**](pubs/ipdps19-upcxx-slides.pdf)

For citation info and other publications, please see [**Publications**](Publications)

## Video Tutorials from the [UPC++ YouTube Channel](https://upcxx.lbl.gov/youtube) (please subscribe!)

[![Hands-on Tutorial for UPC++, presented at SC20](img/tutorial-sc20.png)](https://www.youtube.com/watch?v=4xP9ITPhiPM&list=PLnnjACv-CMkGSovWR0YOblOa2ryCoOaPR&index=1 "Play Hands-on Tutorial for UPC++")
[![Tutorial Materials](img/materials.png)](https://upcxx.lbl.gov/sc20)

## Docker container with UPC++

We maintain a Linux [Docker container with UPC++](https://hub.docker.com/r/upcxx/linux-amd64). 

Assuming you have a Linux-compatible Docker environment, you can get a working
UPC++ environment in seconds with the following command:

```
#!sh

docker run -it --rm upcxx/linux-amd64
```
The UPC++ commands inside the container are `upcxx` (compiler wrapper) and
`upcxx-run` (run wrapper), and the home directory contains some example codes.
Note this container is designed for test-driving UPC++ on a single node, and is
not intended for long-term development or use in production environments.