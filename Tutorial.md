## A tutorial of UPC++ ##

Note: If you're already familiar with UPC, you may want to checkout a quick [UPC to UPC++ migration guide](https://bitbucket.org/upcxx/upcxx/wiki/Migrate%20UPC%20Programs%20to%20UPC++).  In addition, please see UPC++ examples in "upcxx/examples/basic",  which are very helpful to get you started.

All UPC++ functions and global variables are in the "upcxx" namespace.  Because C++ doesn't support encapsulating macros in a namepsace. UPC++ marcos use "upcxx_" prefix.  If you prefer not to type the "upcxx::" namespace qualifier and are certain that there are no naming conflicts, you may put "using namespace upcxx;" at the beginning of your program.

### Execution Model ###

The execution model of UPC++ is  SPMD (single program multiple data), which is the same as MPI and UPC.   At the parallel job startup time, a UPC++ program creates a user-specified number of logical execution units. Each UPC++ execution unit has its stream of instructions, a private data space, and a partition of the global address space and is uniquely labeled with a rank. The current UPC++ implementation maps each rank to an OS process but it’s also possible to use OS threads or user-level Pthreads for UPC++ ranks.

### Initialization and Finalization ###
```
#!c++

int upcxx::init(int *argc, char ***argv);

int upcxx::finalize();
```

### Knowing my rank and the number of ranks in the run ###
```
#!c++
uint32_t upcxx::ranks(); // total number of ranks (processes) in the UPC++ job
uint32_t upcxx::myrank(); // my rank in the UPC++ job, which should be in {0, 1, ..., ranks()-1}
```
UPC users may replace THREADS and MYTHREAD by upcxx::ranks() and upcxx::myrank(), respectively.  Or a simple macro can save the change.
```
#!c++
#define THREADS upcxx::ranks()
#define MYTHREAD upcxx::myrank()
```

A complete UPC++ example
```
#!c++
// hello.cpp - Hello world in UPC++
#include <upcxx.h>
#include <iostream>

using namespace upcxx;

int main (int argc, char **argv)
{
  init(&argc, &argv);
  std::cout << "I'm rank " << myrank() << " of " << ranks() << "\n";
  finalize();
  return 0;
}
```

### Shared variables ###
UPC++ shared data in the global address space can be read and written by all UPC++
ranks. UPC++ static shared variable types are implemented by a generic template:
```
#!c++
template<typename T> struct upcxx::shared_var;
```
A shared variable should be defined in the global scope and its lifetime is the entire program execution.
Below is an example of accessing shared variable:
```
#!c++
#include <upcxx.h>
#include <iostream>

upcxx::shared_var<int> sv;

int main(int argc, char **argv)
{ 
  upcxx::init(&argc, &argv);
  sv = 5;
  std::cout << sv;
  upcxx::finalize();
  return 0;
}
```

### Shared arrays ###
```
#!c++
upcxx::shared_array<Type> sa;
sa.init(128); // dynamic allocation at runtime with a total size of 128 elements
sa.init(128, 4); // dynamic allocation with a total size of 128 elements and a blocking factor of 4 elements 
sa[1] = 5;
cout << sa[5];
```

### Global pointers ###
```
#!c++
upcxx::global_ptr<Type> ptr;
```
Unlike the pointer-to-shared type in UPC, global_ptr doesn't have a "*phase*" field and only stores the rank and the local address of the object that it points to.  Therefore, pointer arithmetic on a global_ptr only changes the local address with the arithmetic operation, and never changes the rank of the global_ptr. 

A global pointer has two fields: owner's rank (affinity) and the local address (pointer) on the owner's rank.
```
#!c++
upcxx::global_ptr<Type> ptr;
uint32_t ptr.where(); // return the affinity (owner rank) of the global pointer
Type *local_ptr = ptr.raw_ptr(); // return the local raw pointer 
```

Pointer arithmetic: adding or subtract an integer type of value to/from a global_ptr only changes it's raw pointer and would *not* change its rank.

Global pointer can be dereferenced by the "*" operator as follows:
```
#!c++
*ptr;
```

### Dynamic memory allocation ###
```
#!c++
ptr = upcxx::allocate<Type>(uint32_t rank, size_t count); // allocate "count" elements on rank
upcxx::deallocate(ptr); // free the global memory
```
Note that upcxx::allocate does *not* call the object constructor so you need to call "*placement new*" on the rank of the memory owner/target if you want to invoke the constructor. 
```
#!c++
if (ptr.where() == upcxx::myrank()) 
  new (ptr.raw_ptr()) Obj(); // placement new on the owner/target rank for calling the constructor
```
### One-sided data transfer ###
```
#!c++
// Blocking copy of "count" elements
upcxx::copy(upcxx::global_ptr<Type> src, upcxx::global_ptr<Type> dst, size_t count);

// Non-blocking copy of "count" elements
upcxx::async_copy(upcxx::global_ptr<Type> src, upcxx::global_ptr<Type> dst, size_t count);
upcxx::async_wait(); // wait for the completion of all previously issued async_copy and async operations.
int upcxx::async_try();  // return 1 if all previously issued async operations are completed; return 0 otherwise
```

### Async remote function calls ###
Making a remote function call in UPC++ is almost as easy as making a regular local function call. 
```
#!c++
upcxx::async(rank)(Function, args, ...);
upcxx::async_wait(); // wait for the completion of all previously issued async and async_copy operations.

```

You may use the upcxx_finish keyword to group several async operations together by a lexical scope, i.e., a pair of braces "{ ... }".  Note that the keyword "upcxx_finish" replaces "finish" in our original IPDPS14 paper and earlier implementation.  We change from "finish" to "upcxx_finish" to have naming consistency for all UPC++ macro-based features and avoid name collisions.
```
#!c++
upcxx_finish {
  upcxx::async(rank1)(Function1, args1, ...);
  upcxx::async(rank2)(Function2, args2, ...);
  upcxx::async_copy(src, dst, count); 
} // all previously issued async and async_copy operations are done at this point
```

Additional information about [async](https://bitbucket.org/upcxx/upcxx/wiki/async).

#### Progress function ####
Each UPC++ process (rank) should call the *advance* function to execute incoming tasks sent by other processes. 
```
#!c++
upcxx::advance();
```

#### Synchronization ####
In UPC++, barriers can be used to synchronize across all ranks.  In addition, each rank would call the *advance* function while waiting in a barrier so that progress can be made during a synchronization phase.

```
#!c++
upcxx::barrier();
```
### Implementation notes ###
Each UPC\+\+ rank is implemented as an OS process, the same as an MPI rank.