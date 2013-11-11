You can run UPC\+\+ applications in the same way as you would for MPI or GASNet applications.  For example,
```
#!sh
mpirun -np 4 ./hello
aprun -n 128 ./hello
```
Occasionally, you may need to set some GASNet environment variables.  For example, 
```
#!sh
export GASNET_MAX_SEGSIZE='256MB'  ## increase the global address space per process
mpirun -np 4 ./app
```
Please see [GASNet documentation](http://gasnet.lbl.gov/) for complete info about available knobs.
