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
`async` and `async_copy` can take an optional argument, the pointer to an event object that will be signaled after the current non-blocking operation is completed remotely.  The event object must be pre-allocated by the async caller (e.g., using `new` or defined somewhere).

```
#!c++
event ack;

async(uint32_t rank, event *ack)(FuncType function, T1 arg1, T2 arg2, ...);
async_copy(T* src, T* dst, size_t count, event *ack);
```

You may call the `wait` member function of `event` to wait for the completion of a task, for example, `ack->wait()`.
If you just want to check the completion status of an event without blocking or doing any other UPC++ work, you can use the `try` member function, which returns 1 if the event is signaled and returns 0 otherwise.

Eaxample
```
#!c++
#include <upcxx.h>

upcxx::event e;
upcxx::async_copy(src, dst, count, &e);
upcxx::async_after(rank, &e)(Function, args...); // this async starts after the async_copy completes
upcxx::async_wait();
```