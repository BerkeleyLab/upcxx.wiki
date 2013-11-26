The standard version of GASNet may block on a non-blocking barrier (gasnet_barrier_notify) when using PSHM (process shared-memory).  However, UPC++ requires a truly non-blocking barrier (i.e., the dependencies between notify and wait calls should be a bipartite graph) to avoid deadlocks.  See upcxx/src/barrier.cpp for details. 
The patched version of GASNet turns off the PSHM barrier. Specifically, it disables the PSHM barrier in gasnet/extended-ref/gasnet_extended_refbarrier.c.  The active message (AM) based barriers in GASNet are non-blocking -- gasnet_barrier_notify returns immediately.

Here is the diff:

```
#!c++
diff extended-ref/gasnet_extended_refbarrier.c  extended-ref/gasnet_extended_refbarrier.c.1.22 

100d99
< #if 0 // YZ: disable PSHM_BARRIER because pshm_barrier_notify is blocking!
124d122
< #endif // end of #if 0, don't use PSHM_BARRIER!
126,127d123
< #define GASNETI_PSHM_BARRIER 0
< #define GASNETI_PSHM_BARRIER_HIER 0
```

If you prefer to use the standard release of GASNet, please add "--disable-pshm" when you run "configure" for GASNet or change the C compiler to something like CC="cc -DGASNETI_PSHM_BARRIER_HIER=0", where you replace "cc" with your preferred C compiler.
