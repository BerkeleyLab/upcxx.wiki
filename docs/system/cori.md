# Using UPC++ on NERSC Cori (Haswell and KNL nodes)

![NERSC Cori](../../img/system-cori.jpg)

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
to transparently dispatch commands such as `upcxx` to an install appropriate to
the currently loaded `PrgEnv-{intel,gnu,cray}`, `craype-{haswell,mic-knl}` and
compiler (`intel`, `gcc`, or `cce`) environment modules.

### Environment Modules

In order to access the UPC++ installation on Cori, is it sufficient to
`module load upcxx`.  This environment module is located in the default
`MODULEPATH`.

By default the `upcxx` module will select the latest recommended version of the
UPC++ library. One can see the installed versions with a command like `module
avail upcxx` and optionally explicitly select a particular version with a
command of the form: `module load upcxx/20XX.YY.ZZ`.

On Cori, the UPC++ environment modules select a default network of `aries`.
You can optionally specify this explicitly on the compile line with
`upcxx -network=aries ...`.

### Job launch

The `upcxx-run` utility provided with UPC++ is a relatively simple wrapper,
which in the case of Cori Haswell and KNL nodes uses `srun`, along with the
addition of some sane default core bindings.  To have full control over process
placement and thread pinning, users are advised to consider launching their
UPC++ applications directly with `srun`.  However, one should do so only with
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

On a system like Cori, there are multiple complications related to launch of
executables compiled for `-network=smp` such that no use of `srun` (or simple
wrappers around it) can provide a satisfactory solution in general.  Therefore,
we recommend that for single-node (shared memory) application runs on Cori, one
should compile for the default network (aries).  It is also acceptable to use
`-network=mpi`, such as may be required for some hybrid applications (UPC++ and
MPI in the same executable).  However, note that in multi-node runs
`-network=mpi` imposes a significant performance penalty.

### Batch jobs

By default, batch jobs on Cori inherit both `$PATH` and the `$MODULEPATH` from
the environment at the time the job is submitted/requested using `sbatch` or
`salloc`.  So, no additional steps are needed to use `upcxx-run` if a `upcxx`
environment module was loaded when `sbatch` or `salloc` ran.

### Interactive example:  
```bash
cori$ module load upcxx

cori$ module switch craype-haswell craype-mic-knl # both work

cori$ upcxx --version
UPC++ version 2022.9.0  / gex-2022.9.0-0-gc2b830e
Citing UPC++ in publication? Please see: https://upcxx.lbl.gov/publications
Copyright (c) 2022, The Regents of the University of California,
through Lawrence Berkeley National Laboratory.
https://upcxx.lbl.gov

icpc (ICC) 19.0.3.199 20190206
Copyright (C) 1985-2019 Intel Corporation.  All rights reserved.

cori$ upcxx -O hello-world.cpp -o hello-world.x

cori$ salloc -C knl -q interactive --nodes 2
salloc: Granted job allocation 28703076
salloc: Waiting for resource configuration
salloc: Nodes nid0[2350-2351] are ready for job

nid02350$ upcxx-run -n 4 -N 2 ./hello-world.x
Hello world from process 0 out of 4 processes
Hello world from process 2 out of 4 processes
Hello world from process 1 out of 4 processes
Hello world from process 3 out of 4 processes
```

### CMake

A `UPCXX` CMake package is provided in the UPC++ install on Cori, as
described in [README.md](../../README.md).  Thus with the `upcxx` environment
module loaded, CMake should "just work" on Cori.  However, `/usr/bin/cmake` on
Cori is fairly old and users may want to use a newer version via `module load
cmake`.

### Running 64-PPN on Haswell Nodes

Running 64 UPC++ processes per node on Cori Haswell nodes (using both
hardware threads of all 32 cores) requires a non-default value (`4M` or larger)
for the default size of "hugepages".  This can be achieved by loading an
appropriate `craype-hugepages[size]` environment module at run time or by
setting the environment variable `$HUGETLB_DEFAULT_PAGE_SIZE` to a supported
value of `4M` or larger.

For more information on hugepages, run `man intro_hugepages` on a Cori login
node.  However, one should disregard the text describing PGAS models (and
`$XT_SYMMETRIC_HEAP_SIZE` in particular) as these apply to the Cray-provided
PGAS implementations, and not to GASNet-based ones such as UPC++.

----

[Information about UPC++ installs on other production systems](../site-docs.md)

Please report any errors or omissions in the
[issue tracker](https://upcxx-bugs.lbl.gov).
