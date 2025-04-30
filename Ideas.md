# New Keyword / memory allocations
By:

```c
MyType *john = @new;
```

that will translate to:

```c
MyType *john = malloc(sizeof(MyType));
```

in cases where the type is not known, as accessing the attributes of an structure, we need to define the type explicitly:

```c
MyType *john = @new MyType;
```

If the type was defined using cee, maybe we can create an way to define an constructor of that type, so we can do:

```c
MyType *john = @new MyType(my_var);
```

# Arena allocator
The allocation itself is being made using `malloc`, but maybe we can customize how we allocate memory:

```c
@arena as arena {
    MyType *john = @new MyType using arena
}
```

# Memory deallocation / destructors
```c
with my_var, my_other_var {
    printf(...);
}
```

Ou no estilo Golang:
```c
defer free(my_var), arena_free(my_other_var) {
   MyType *my_var = @new;
}
```

# Imports suggars
```c
use stdlib
use "mylib"
use my_other_lib.c
```

# Asserts in productions
```c
@assert x != NULL
```

that would be compiled into
```c
if (!(x != NULL))
{
    // here we need to define what happens, if we return an error object, for example
}
```