# Excellent C Code
###
```c
// static_assert(x) will generate a compile-time error if 'x' is false;
#define static_assert(x) switch(x) case 0: case (x):
```