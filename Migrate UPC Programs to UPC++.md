* Change the header file

```
#!c++
#include <upc.h> // UPC

#include <upcxx.h> // UPC++
```
|   Feature |  UPC  |   UPC++ |  
|------------- |----------|-------------|
| Job Size | THREADS | THREADS or upcxx::ranks() |
|   My ID    |  MYTHREAD |   MYTHREAD or upcxx::myrank() |  
|  shared variables |  shared Type v;  |   shared_var<Type> v; | 
|
