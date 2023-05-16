# Virtual Tutorial: **Introduction to High-Performance Parallel Distributed Computing using Chapel, UPC++ and Coarray Fortran**

The Pagoda project is pleased to announce a two-day tutorial, co-sponsored by the [Oak Ridge Leadership Computing Facility (OLCF)](https://www.olcf.ornl.gov/calendar/introduction-to-high-performance-parallel-distributed-computing-using-chapel-upc-and-coarray-fortran/), the [National Energy Research Scientific Computing Center (NERSC)](https://www.nersc.gov/users/training/events/introduction-to-high-performance-parallel-distributed-computing-using-chapel-upc-and-coarry-fortran-july-2023/) and the [Exascale Computing Project (ECP)](https://www.exascaleproject.org/event/pgas-2023/). This tutorial introduces HPC distributed computing using three alternative parallel programming models: [Chapel](https://chapel-lang.org/), [UPC++](https://upcxx.lbl.gov), and [Coarray Fortran](https://fortran-lang.org/). The goal is to demonstrate basic concepts of distributed programming, highlight the benefits of each model and provide experience in running examples with each.

**When**: Wed/Thu July 26-27, 2023 | noon - 3:15pm Eastern time    
**Where**: An interactive virtual tutorial held online    
**Registration**: [**Click here to register for free!**](https://exascaleproject.zoomgov.com/meeting/register/vJIsc-GtqDorG1ZsNcaxUa8c7BYpSKkIP48)

## Abstract:

A majority of HPC system users utilize scripting languages such as Python to prototype their computations, coordinate their large executions, and analyze the data resulting from their computations.  Python is great for these many uses, but it frequently falls short when significantly scaling up the amount of data and computation, as required to fully leverage HPC system resources.  In this tutorial, we show how example computations such as heat diffusion, k-mer counting, file processing, and distributed maps can be written to efficiently leverage distributed computing resources in the Chapel, UPC++, and Fortran parallel programming models. This tutorial should be accessible to users with little-to-no parallel programming experience, and everyone is welcome.  A partial differential equation example will be demonstrated in all three programming models along with performance and scaling results on big machines.  That example and others will be provided in a cloud instance and Docker container.  Attendees will be shown how to compile and run these programming examples, and provided opportunities to experiment with different parameters and code alternatives while being able to ask questions and share their own observations.  Come join us to learn about some productive and performant parallel programming models!

## Hands-on tutorial activities

The tutorial will include a number of interactive hands-on examples, providing attendees with experience in reading and running code that takes advantage of features of each programming model. We will provide a cloud-based desktop where users can simply log in with any web browser and get access to a working programming environment for all three models with copies of all the hands-on examples. We will also provide a container that can be run with Docker, Singularity, and Podman for participants to "take home".

### Heat diffusion example code

In addition to example codes highlighting the features of each programming model, we will also provide attendees 2d heat diffusion solver example written using each of the three models. Attendees will be invited to run and analyze this example as a means to compare and contrast the differences between models and gain understanding of each.

An "sneak peek" of this example is available in the following repositories:

* [**2d Heat Diffusion in Chapel**](https://github.com/mstrout/ChapelForPythonProgrammersFeb2023/tree/main/heat_fd_solvers)
* [**2d Heat Diffusion in UPC++**](https://bitbucket.org/berkeleylab/upcxx-extras/src/tutorial-2023-07/examples/heat2d/)
* [**2d Heat Diffusion in Fortran coarrays**](https://github.com/BerkeleyLab/matcha/tree/main/example)

(This example remains under development and might change in minor ways before the tutorial.)

## Speakers:

### Dr. Michelle Mills Strout 

![Michelle Mills Strout](img/michelle-strout.jpg)

* Senior Engineering Manager at **Hewlett Packard Enterprise**
* Affiliate Faculty of Computer Science at **University of Arizona**

Prof. Michelle Mills Strout has led the Chapel project at Hewlett Packard Enterprise since January 2021. She is also an Affiliate Professor at the University of Arizona in Computer Science, where she was a full Professor for 2015 through 2022. Michelle has been teaching in Computer Science since 2000. Michelle’s main research area is high performance computing and her research interests include compilers, scientific computing, and software engineering. She especially enjoys collaborating with domain scientists to understand their high performance computing needs and how parallel programming models can help.  Dr. Strout earned her Ph.D. at the University of California, San Diego in 2003 with Jeanne Ferrante and Larry Carter as co-advisors. Michelle has two adult children who she hangs out with whenever possible. In her free time, Michelle enjoys hiking, boating, downhill skiing, and reading.

### Dr. Damian Rouson 

![Damian Rouson](img/damian-rouson.jpg)

* Computer Languages and Systems Software Group Lead at **Lawrence Berkeley National Laboratory**
* President of **Archaeologic Inc.** and **Sourcery Institute** 

Dr. Damian Rouson is the Group Lead for the Computer Languages and Systems Software Group at Lawrence Berkeley National Laboratory. His research focuses on accelerating computational science and engineering applications using partitioned global address space programming models and emerging hardware, including GPUs and AI accelerators. He was awarded a 2020 Better Scientific Software Fellowship by the Exascale Computing Project. He leads the development of the OpenCoarrays parallel runtime library. He co-authored the textbook Scientific Software Design: The Object-Oriented Way (Cambridge Press 2011) and has taught related courses and tutorials at universities, labs and conferences. He has held staff and faculty appointments at universities and labs in the U.S. and Europe. He received a B.S. from Howard University and M.S./Ph.D. from Stanford University, all in Mechanical Engineering. He founded the software consultancy Archaeologic, Inc. and the California not-for-profit Sourcery Institute.

### Dr. Amir Kamil

![Amir Kamil](img/amir-kamil.jpg)

* Lecturer at **University of Michigan** 
* Visiting Faculty at **Lawrence Berkeley National Laboratory**

Dr. Amir Kamil is a Lecturer in Electrical Engineering and Computer Science at the University of Michigan and Visiting Faculty at Lawrence Berkeley National Laboratory. He earned his Ph.D in Computer Science from UC Berkeley. Prior to joining the University of Michigan faculty, Dr. Kamil was a postdoctoral scholar and lecturer at UC Berkeley and a postdoctoral researcher at Lawrence Berkeley National Laboratory. He remains affiliated with the Computer Languages and Systems Software group at LBNL. His research interests include compiler analysis, optimization, and programming models for high-performance computing, diversity and inclusion in computing, and software tools for computer-science education.

----

[**Click here to register for free!**](https://exascaleproject.zoomgov.com/meeting/register/vJIsc-GtqDorG1ZsNcaxUa8c7BYpSKkIP48)


**More information coming soon!!**