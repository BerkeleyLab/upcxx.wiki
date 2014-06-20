### Async remote function calls ###
```
#!c++
upcxx::async(rank)(Function, arg1, arg2, ...);
upcxx::async_wait(); // wait for the completion of all previously issued async_copy and async operations.
```

### async with finish  ###
```
#!c++
#include <upcxx.h>
#include <finish.h> // for introducing the finish keyword (implemented as a macro)

finish {
  upcxx::async(rank)(Function, args...);
  upcxx::async(rank)(Function, args...);
  upcxx::async_copy(src, dst, count);
} // all upcxx::asyncs and async_copys in the finish scope are completed by here
```

### async with events ###
```
#!c++
#include <upcxx.h>

upcxx::event e;
upcxx::async_copy(src, dst, count, &e);
upcxx::async_after(rank, &e)(Function, args...); // this async starts after the async_copy completes
upcxx::async_wait();
```
