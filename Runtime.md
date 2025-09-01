# Embedding the runtime
Since this entire project was designed to be used with a game engine, it is also
very easy to embed into other programs/projects. In the following few sections,
you will be guided through the process of embedding the runtime step by step.
> [!NOTE]
> example code is mostly written in C

## Initializing the runtime
Initializing the runtime is as easy as calling `baranium_init_runtime`.
The return value of `baranium_init_runtime` is a pointer to the runtime handle.
However simply initializing the runtime is not enough.
The newly initialized runtime has to be set as the new current context which can be done using `baranium_set_context`, since multiple runtimes can be created at once.
> [!NOTE]
> Only one runtime can be the current context

In order to properly close the runtime handle, the user has to call `baranium_cleanup` at the end of
execution with the appropriate runtime handle as an argument. Otherwise memory leaks will occur.

Example:
```c
#include <baranium/runtime.h>

int main(const int argc, const char* argv[])
{
    // do stuff ...

    // create and store the context
    baranium_runtime* runtime = baranium_init_runtime();
    baranium_set_context(runtime); // set the current context

    // do some runtime stuff ...

    baranium_dispose_runtime(runtime);

    // other cleanup stuff ...
}
```

Another important aspect is setting the runtime library path.
The library path specified where the runtime should search for dependency libraries.
This can simply be done by passing the desired library path to `baranium_runtime_set_library_path`.

## Opening and closing scripts

To open scripts you first have to open a handle and then using that handle, initialize a script object.
```c
//...

baranium_handle* handle = baranium_open_handle("path/to/your/script/binary");
baranium_script* script = baranium_open_script(handle);

// your code

// at end before runtime dispose
baranium_close_script(script);
baranium_close_handle(handle); // technically not needed because runtime disposal takes care of all open handles

```

## Getting ID's
ID's play a key role in the runtime.
ID's are stored in the `index_t` datatype and are used to identify functions, variables and fields.
Getting the ID of some name is fairly easy.
To get the ID of a function/variable name within a script, just do the following:
```c
baranium_script* script = .....; // required to get an ID

index_t mainIndex = baranium_script_get_id_of(script, "main");
```

You can also get an ID without having a runtime initialized by doing the following:
```c
index_t mainIndex = baranium_get_id_of_name("main");
```
> [!NOTE]
> Using the second method does NOT ensure that the given ID is existent within the script.

## Getting and calling functions
Getting a function from a script is relatively easy.
It can be done using either the function name or an ID.
Like everything else, functions also have to be disposed after having been used.
Here's an example on how to get and dispose a function:
```c
baranium_function* main = baranium_script_get_function_by_id(script, mainIndex); // if an index has been given already
// otherwise use this:
main = baranium_script_get_function(script, "main");

// calling the function

baranium_functin_dispose(main);
```

To actually call the function, you have to give the function some arguments.
Like all functions, you can specify arguments that are required.
Arguments are specified in the `baranium_function_call_data_t` structure.
It contains the actual data and the types and the count of how many arguments have been given.
Data is stored in the `baranium_value_t` type, which looks like this:
```c
typedef union baranium_value_t
{
    float numfloat;
    double numdouble;

    uint8_t num8;
    uint16_t num16;
    uint32_t num32;
    uint64_t num64;

    int8_t snum8;
    int16_t snum16;
    int32_t snum32;
    int64_t snum64;

    char* str;
    void* ptr;
} baranium_value_t;
```

Here's an example of specifying arguments and calling a function:
```c
baranium_function_call_data_t args = {
    .data = (baranium_value_t[]){
        (baranium_value_t){.str="Hello from this abandoned world."}
    },
    .types = (baranium_variable_type_t[]){
        BARANIUM_VARIABLE_TYPE_STRING
    },
    .count = 1
};
baranium_function_call(main, args);
```

Function return values are stored inside the function object so for using the return value you have to use it BEFORE disposing the function.
An example for getting a signed 32-bit integer return value:
```c
baranium_function_call(main, (baranium_function_call_data_t){NULL,NULL,0}); // for calling without arguments
int value = main->return_data.value.snum32;
// do something with the value
baranium_function_dispose(main);

```
Please note that for further use of return values after the disposal you have to duplicate the value.
This includes duplicating a given string or object with whatever duplication methods needed and handling those duplicated objects yourself.

## Using fields
Similar to getting a function, getting a field from a script is relatively easy.
The key difference is that fields dont have to be disposed when done with them, as they will be disposed whenever the script gets disposed.
Here's an example on how to get a field from a script:
```c
baranium_field* myAwesomeField = baranium_script_get_field_by_id(script, index); // if an index has been given already
// otherwise use this:
myAwesomeField = baranium_script_get_field(script, "myAwesomeField");
```

To actually get and use the values of the field you can use `baranium_field_get_value` and `baranium_field_set_value`.
`baranium_field_get_value` is designed so that you will have a copy of the field's value in any format you desire.
`baranium_field_set_value` is there to set the value of the field, values that are not the same type will get converted to the type of the field automatically.
The value provided to `baranium_field_set_value` does not have to be a duplicated value and will not be altered in any way.
Here's example usage of getting and setting the value of a field:
```c
baranium_field* myAwesomeField = ...; // get the field from the script

// getting the value
baranium_value_t value =  baranium_field_get_value(myAwesomeField, BARANIUM_VARIABLE_TYPE_INT32); // converts the value to an int32 while getting it

value.int16 = -1; // do your own stuff to the value or with the value

// set the value of the field
baranium_field_set_value(myAwesomeField, value, BARANIUM_VARIABLE_TYPE_INT16); // specify the current value type when setting the value
```


## Callbacks
You can specify callbacks to C functions for the runtime that will be called for certain functions.
An example of this is the provided standard library.
All standard library functions are callbacks to the C standard library functions in one way or another.

### Defining callbacks
Defining your own callbacks with the api is simpler than it might seem.
To start defining your callback you can do the following:
```c
BARANIUM_CALLBACK_DEFINE(fileopenmethod)
{
    BARANIUM_CALLBACK_INIT(0, 0);

    /// do stuff.....
}
```

`BARANIUM_CALLBACK_DEFINE` takes in a single parameter for the function name that it should be a callback for.
Note that it does not require quotes, this is because it also generates a matching callback function definition for you.
Inside the function you have to initialize the callback using `BARANIUM_CALLBACK_INIT`.
It takes in the minimum argument count and the maximum argument count as parameters.

To use arguments passed on from the runtime, you have to use `BARANIUM_CALLBACK_GET_VARIABLE_VALUE`.
It takes in:
- `type_def`: Variable type
- `name`: Variable name
- `defaultvalue`: Initial default value
- `target_type`: Target baranium variable type to expect
- `param_index`: Index of the parameter

Here is example usage of this function:
```c
BARANIUM_CALLBACK_GET_VARIABLE_VALUE(char*, filename, NULL, BARANIUM_VARIABLE_TYPE_STRING, 0);

FILE* file = NULL;
if (filename != NULL)
    fopen(filename, "r");
```

Returning values to the runtime is also not that difficult.
All that is needed is the result of the function stored inside a `baranium_compiled_variable` variable.
A `baranium_compiled_variable` contains 3 properties, a datatype, a `baranium_value_t` value and the size of the variable in bytes, usually derived from the datatype.
Here's an example for returning a value from a callback:
```c
baranium_compiled_variable result = {BARANIUM_VARIABLE_TYPE_OBJECT, {.ptr = file}, baranium_variable_get_size_of_type(BARANIUM_VARIABLE_TYPE_OBJECT)};
BARANIUM_CALLBACK_RETURN_VARIABLE(result);
```
Note that for string types you have to specify the length of the string instead of the datatype size.

### Registering callbacks
For registering a callback you need an active runtime.
Callbacks should be setup before opening scripts as otherwise script execution may fail.
Registering a callback is as easy as providing the name of the function (aka what you put as parameter in `BARANIUM_CALLBACK_DEFINE`) and the number of arguments.

As an example, to register the example callback that was adressed in [defining callbacks](#defining-callbacks) you can do the following:
```c
// `fileopenmethod` is the callback itself, `2` is the number of arguments expected
BARANIUM_CALLBACK_ADD(fileopenmethod, 2);
```

## Have fun!
That's all!
Now have fun!
