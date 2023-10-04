# Using UPC++ on ALCF Theta

![ALCF Theta](../../img/system-theta.jpg)

This document is a continuous work-in-progress, intended to provide up-to-date
information on a public install maintained by (or in collaboration with) the
UPC++ team.  However, systems are constantly changing.  So, please report any
errors or omissions in the [issue tracker](https://upcxx-bugs.lbl.gov).

Typically installs of UPC++ are maintained only for the current default
versions of the system-provided environment modules such as for PrgEnv and
compiler.

This document is not a replacement for the documentation provided by the
centers, and assumes general familiarity with the use of the system.

### General

Stable installs are available through environment modules.  A wrapper is used
to transparently dispatch commands such as `upcxx` to an install appropriate
to the currently loaded `PrgEnv-{intel,gnu,cray}` and compiler (`intel`,
`gcc`, or `cce`) environment modules.

### Environment Modules

In order to access the UPC++ installation on Theta, one must run  
```bash
$ module use /lus/eagle/projects/CSC250STPM17/theta/modulefiles
```
to add a non-default directory to the `MODULEPATH` before the UPC++ environment
modules will be accessible.  We recommend inclusion of this command in one's
shell startup files, such as `$HOME/.login` or `$HOME/.bash_profile`.

If not adding the command to one's shell startup files, the `module use ...`
command will be required once per login shell and batch job in which you need a
`upcxx` environment module.

It is also possible to instead include the required command in ones
`$HOME/.modulerc` to make it persistent.  This file must begin with a
`#%Module` line to be accepted by the `module` command.  This approach may
have a slight advantage over the shell startup files in that a `module use ...`
is not needed in a batch job (though `module load upcxx` still is).  
A complete `.modulerc` suitable for Theta:
```
#%Module
module use /lus/eagle/projects/CSC250STPM17/theta/modulefiles
```

By default the `upcxx` module will select the latest recommended version of the
UPC++ library. One can see the installed versions with a command like `module
avail upcxx` and optionally explicitly select a particular version with a
command of the form: `module load upcxx/20XX.YY.ZZ`.

On Theta, the UPC++ environment modules select a default network of `aries`.
You can optionally specify this explicitly on the compile line with
`upcxx -network=aries ...`.

### Job launch

The `upcxx-run` utility provided with UPC++ is a relatively simple wrapper,
which in the case of Theta uses `aprun`.  To have full control over process
placement and thread pinning, users are advised to consider launching their
UPC++ applications directly with `aprun`.  However, one should do so only with
the `upcxx` environment module loaded to ensure the appropriate environment
variable settings.

If you would normally have passed `-shared-heap` to `upcxx-run`, then it is
particularly important that both `UPCXX_SHARED_HEAP_SIZE` and
`GASNET_MAX_SEGSIZE` be set accordingly.  The values of those and other
potentially relevant environment variables set (or inherited) by `upcxx-run`
can be listed by adding `-show` to your `upcxx-run` command (which will print
useful information but not run anything).  
Additional information is available in the
[Advanced Job Launch](https://upcxx.lbl.gov/docs/html/guide.html#advanced-job-launch)
chapter of the UPC++ v1.0 Programmer's Guide.

### Single-node runs

On a system like Theta, there are multiple complications related to launch of
executables compiled for `-network=smp` such that no use of `aprun` (or simple
wrappers around it) can provide a satisfactory solution in general.  Therefore,
we recommend that for single-node (shared memory) application runs on Theta,
one should compile for the default network (aries).  It is also acceptable to
use `-network=mpi`, such as may be required for some hybrid applications (UPC++
and MPI in the same executable).  However, note that in multi-node runs
`-network=mpi` imposes a significant performance penalty.

### Batch jobs 

COBALT jobs (both batch and interactive) do *not* inherit the necessary
settings from the submit-time environment, meaning both the `module use ...`
and `module load upcxx` may be required in batch jobs which use `upcxx-run`.
This is shown in the example below.

### Interactive example
```bash
theta$ module use /lus/eagle/projects/CSC250STPM17/theta/modulefiles
theta$ module load upcxx

theta$ upcxx --version
UPC++ version 2022.9.0  / gex-2022.9.0-0-gc2b830e
Citing UPC++ in publication? Please see: https://upcxx.lbl.gov/publications
Copyright (c) 2022, The Regents of the University of California,
through Lawrence Berkeley National Laboratory.
https://upcxx.lbl.gov

icpc (ICC) 19.1.0.166 20191121
Copyright (C) 1985-2019 Intel Corporation.  All rights reserved.

theta$ upcxx -O hello-world.cpp -o hello-world.x

theta$ qsub -q debug-cache-quad -t 10 -n 2 -A CSC250STPM17 -I
Connecting to thetamom3 for interactive qsub...
Job routed to queue "debug-cache-quad".
Memory mode set to cache quad for queue debug-cache-quad
Wait for job 418194 to start...
Opening interactive session to 3833,3836
thetamom3$ # Note that modules have reset to defaults
thetamom3$ module use /lus/eagle/projects/CSC250STPM17/theta/modulefiles
thetamom3$ module load upcxx
thetamom3$ upcxx-run -n 4 -N 2 ./a.out
Hello from 0 of 4
Hello from 1 of 4
Hello from 3 of 4
Hello from 2 of 4
```

### CMake

A `UPCXX` CMake package is provided in the UPC++ install on Theta, as
described in [README.md](../../README.md).  While `/usr/bin/cmake` is too old,
sufficiently new CMake versions are available on Theta via `module load cmake`.
With the `upcxx` and `cmake` environment modules both loaded, CMake should
"just work" on Theta.

----

[Information about UPC++ installs on other production systems](../site-docs.md)

Please report any errors or omissions in the
[issue tracker](https://upcxx-bugs.lbl.gov).
