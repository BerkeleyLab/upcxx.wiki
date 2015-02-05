# UPC++ Equivalents of UPC Features #

*All UPC++ types and functions are default to be in the `upcxx` namespace!  For example, `shared_var` is `upcxx::shared_var`.
*

|   Feature |  UPC  |   UPC++ |  
|------------- |----------|-------------|
| Header file | `#include <upc.h>` | `#include <upcxx.h>` |
| Job size | `THREADS` | `THREADS` or `upcxx::ranks()` |
|   My ID    |  `MYTHREAD` |   `MYTHREAD` or `upcxx::myrank()` |  
|  Shared variables |  `shared Type v;`  |   `shared_var<Type> v;` | 
| Shared arrays | `shared [BF] Type a[size];` |  `shared_array<Type> a;  a.init(size, BF);` |
| Pointer-to-shared | `shared Type *p;` |  `global_ptr<Type> p;` |
| Memory allocation | `shared void* upc_alloc(nbytes);` | `global_ptr<Type>  allocate<Type>(rank, count);` |
| Memory deallocation | `void upc_free(shared void* p);` |  `void deallocate(global_ptr<Type>  p);` |
| Bulk data transfer | `upc_memcpy(dst, src, sz);` | `copy<Type>(src, dst, count);` |
| Non-blocking data transfer | `upc_memcpy_nbi(dst, src, sz);` | `async_copy<Type>(src, dst, count);` |
| Memory fence | `upc_fence;` | `upcxx::async_wait();` |
| Barrier | `upcxx_barrier;` | `upcxx::barrier();` |
| Affinity query | `upc_threadof(ptr)` | `ptr.where()` |









