### Async remote function calls ###
```
#!c++
upcxx::async(rank)(Function, arg1, arg2, ...);
upcxx::async_wait(); // wait for the completion of all previously issued async_copy and async operations.
```
