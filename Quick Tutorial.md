## A short tutorial of UPC++ ##


### Self introspection ###
```
#!c++
THREADS // number of UPC\+\+ threads in the job
MYTHREAD // my UPC\+\+ thread ID, from 0 ... THREADS-1
```

### Shared variables ###
```
#!c++
shared_var<Type> var_name;
```

### Shared arrays ###
```
#!c++
shared_array<Type> array_name;
```

### Global pointers ###
```
#!c++
global_ptr<Type> ptr;
```
### Dynamic memory allocation ###
```
#!c++
global_ptr<Type> allocate<Type>(int thread_id, size_t count);
```

### One-sided memcpy ###
```
#!c++
copy(global_ptr<Type> src, global_ptr<Type> dst, size_t count);
```

### Async remote function calls ###
```
#!c++
async(thread_id)(Function, arg1, arg2, ...);

```

### Implementation notes ###
A UPC\+\+ is implemented by an OS process.