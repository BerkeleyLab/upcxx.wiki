GASNet barrier may block on a non-blocking call (gasnet_barrier_notify) when using with PSHM (process shared-memory).  However, UPC++ requires a truly non-blocking barrier (i.e., the dependencies between notify and wait calls should be a bipartite graph) to avoid deadlocks when executing asynchronous tasks.  If you build your own GASNet, we recommend to turn off the PSHM barrier at configure time by adding CC="cc -DGASNETI_PSHM_BARRIER_HIER=0" or CFLAGS="-DGASNETI_PSHM_BARRIER_HIER=0" when you run "configure" for GASNet. 
For example, the following command is for running configure on Cray XC30:
```
#!sh
~/gasnet/cross-configure-crayxc-linux CC="cc -DGASNETI_PSHM_BARRIER_HIER=0"
```
Please replace "cc" with your preferred C compiler. 


