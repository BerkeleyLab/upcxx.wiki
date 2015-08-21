GASNet barrier may block on a non-blocking call (gasnet_barrier_notify) when using with PSHM (process shared-memory).  However, UPC++ requires a truly non-blocking barrier (i.e., the dependencies between notify and wait calls should be a bipartite graph) to avoid deadlocks when executing asynchronous tasks.  If you build your own GASNet, we recommend you to turn off the PSHM barrier at configure time by adding CC="cc -DGASNETI_PSHM_BARRIER_HIER=0" to the GASNet "configure" command.   
For example, the following command is for running configure on Cray XC30:
```
#!sh
~/gasnet/cross-configure-crayxc-linux CC="cc -DGASNETI_PSHM_BARRIER_HIER=0"
```
Please replace "cc" with your preferred C compiler on your systems.  Note that GASNet's configure will ignore any setting of CFLAGS or CXXFLAGS.  Therefore, we need to pass the required "-DGASNETI_PSHM_BARRIER_HIER=0" flag to the C compiler by setting CC.

If you use a standard installation of GASNet, you may turn off the PSHM feature completely at runtime by setting the following environment variable:
```
#!sh
export GASNET_SUPERNODE_MAXSIZE=1  ## disable process shared memory (pshm) if your code deadlocks
```
The differences between the build time approach and the runtime approach to turn off PSHM barrier is that the build time approach only turns off PSHM barrier while keeping PSHM for communication but the runtime approach turns off PSHM completely, which may slow down intra-node communication.