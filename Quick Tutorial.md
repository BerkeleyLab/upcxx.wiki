## A quick tutorial of UPC++ ##
(Please also see UPC++ examples in "upcxx/examples/basic",  which are very helpful to get you started.)

### Self introspection ###
```
#!c++
upcxx::ranks() // number of total ranks (processes) in the UPC++ job
upcxx::myrank() // my rank in the UPC++ job, which should be in {0, 1, ..., ranks()-1}
// THREADS is the same as upcxx::ranks() and is for backward compatibility with UPC
// MYTHREAD is the same as upcxx::myrank() and is for backward compatibility with UPC
```

### Shared variables ###
```
#!c++
upcxx::shared_var<Type> var_name;
// Example usage
upcxx::shared_var<int> sv;
sv = 5;
cout << sv;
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


### Dynamic memory allocation ###
```
#!c++
ptr = upcxx::allocate<Type>(uint32_t rank, size_t count); // allocate "count" elements on rank
upcxx::deallocate(ptr); // free the global memory
```
Note that upcxx::allocate does *not* call the object constructor so you would need to call "placement new" (e.g., new (ptr.raw_ptr()) Obj(); ) on the owner rank of the memory if you want to invoke the constructor. 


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
```
#!c++
upcxx::async(rank)(Function, arg1, arg2, ...);
upcxx::async_wait(); // wait for the completion of all previously issued async_copy and async operations.
```

### Implementation notes ###
Each UPC\+\+ rank is implemented as an OS process, the same as an MPI rank.