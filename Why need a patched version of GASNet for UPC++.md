The vanilla version of GASNet barrier may block on a non-blocking call (gasnet_barrier_notify) when using with PSHM (process shared-memory).  However, UPC++ requires a truly non-blocking barrier (i.e., the dependencies between notify and wait calls should be a bipartite graph) to avoid deadlocks when executing asynchronous tasks.  We provide a patch to turn off the PSHM barrier. Specifically, it disables the PSHM barrier in gasnet/extended-ref/gasnet_extended_refbarrier.c.  The active message (AM) based barriers in GASNet are fine.

Here is the [patch](https://bitbucket.org/upcxx/upcxx/downloads/gasnet_extended_refbarrier.c.patch).

To apply the patch to the GASNet source code
```
#!sh
patch GASNet-1.24.0/extended-ref/gasnet_extended_refbarrier.c < gasnet_extended_refbarrier.c.patch 

```

If you prefer to use the unmodified release of GASNet, please consider to add CC="cc -DGASNETI_PSHM_BARRIER_HIER=0" or CFLAGS="-DGASNETI_PSHM_BARRIER_HIER=0" when you run "configure" for GASNet. Please replace "cc" with your preferred C compiler.
