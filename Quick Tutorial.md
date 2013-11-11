## A quick tutorial of UPC++ ##
(Under development)

### Self introspection ###
```
#!c++
THREADS // number of UPC++ threads in the job
MYTHREAD // my UPC++ thread ID, from 0 ... THREADS-1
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
upcxx::shared_array<Type, Block_Size> sa;
sa.init(size_t sz); // dynamic initialization at runtime
sa[1] = 5;
cout << sa[5];
```

### Global pointers ###
```
#!c++
upcxx::global_ptr<Type> ptr;
```
### Dynamic memory allocation ###
```
#!c++
upcxx::global_ptr<Type> upcxx::allocate<Type>(int thread_id, size_t count);
```

### One-sided data transfer ###
```
#!c++
upcxx::copy(upcxx::global_ptr<Type> src, upcxx::global_ptr<Type> dst, size_t count);
```

### Async remote function calls ###
```
#!c++
upcxx::async(thread_id)(Function, arg1, arg2, ...);
upcxx::wait();
```

### Implementation notes ###
Each UPC\+\+ thread is implemented as an OS process, the same as an MPI rank.