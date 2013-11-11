## A short tutorial of UPC++ ##

THREADS - number of UPC\+\+ threads in the job

MYTHREAD - my UPC\+\+ thread ID, from 0 ... THREADS-1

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

### Dynamic memory allocation ###

### One-sided memcpy ###

### Async remote function calls ###

```
#!c++
async(thread_id)(Function, arg1, arg2, ...);

```

### Implementation notes ###
A UPC\+\+ is implemented by an OS process.
