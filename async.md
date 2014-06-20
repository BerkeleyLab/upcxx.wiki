### Async remote function calls ###
```
#!c++
upcxx::async(rank)(Function, arg1, arg2, ...);
upcxx::async_wait(); // wait for the completion of all previously issued async_copy and async operations.
```

### async with finish  ###
```
#!c++
#include <finish.h> // for introducing the finish keyword (implemented as a macro)

finish {
  upcxx::async(rank)(Function, arg1, arg2, ...);
  upcxx::async(rank)(Function, arg1, arg2, ...);
} // all upcxx::asyncs in the finish scope are completed by here
```

### async with events ###
