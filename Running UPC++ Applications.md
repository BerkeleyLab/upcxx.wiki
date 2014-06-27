You can run UPC\+\+ applications in the same way as you would for MPI or GASNet applications.  For example,
```
#!sh
mpirun -np 4 ./hello
aprun -n 128 ./hello
```
You may need to set some GASNet environment variables in your job script or in the interactive shell.  For example, 
```
#!sh
export GASNET_MAX_SEGSIZE='256MB'  ## increase the global address space per process
export GASNET_SUPERNODE_MAXSIZE=1  ## disable process shared memory (pshm) if your code deadlocks
mpirun -np 4 ./app
```
Please see [GASNet documentation](http://gasnet.lbl.gov/) for the details about available knobs.
