# Embedding the compiler
Since the rewrite of the compiler, it is now very easy to embed the compiler into other programs/projects. In the following few sections,
you will be guided through the process of embedding the compiler step by step.
> [!NOTE]
> example code is written in C

## Initializing the compiler
Initializing the compiler requires creating a compiler context.
The compiler context has to be disposed after all operations have completed successfully or compilation is fully done.
Here's an example for initializing and disposing a compiler context:
```c
baranium_compiler_context* context = baranium_compiler_context_init();

// do stuff...

baranium_compiler_context_dispose(context);
```

The compiler comes with it's own preprocessor that is used for resolving defines and includes.
Adding an include path is as easy as this:
```c
baranium_preprocessor_add_include_path("path");
```
And adding defines can be done like this:
```c
baranium_preprocessor_add_define("define_name", "\"replacement\"");
```
> [!NOTE]
> Define replacements will be tokenized in the language, so you can specify numbers inside the string and they will get recognized as numbers or whatever datatype is recognized.

## Libraries
To properly use libraries you first have to setup the library path/search directory.
To do this simply call `baranium_compiler_context_set_library_directory` with the context and the desired library path, like the following:
```c
baranium_compiler_context_set_library_directory(context, "path");
```

Adding libraries on the other hand is as easy as proving both the context and the name of the library:
```c
baranium_compiler_context_add_library(context, "library_name");
```

## Source files
Adding sources to the compiler to compile them is very simple.
All that is needed is to open a file handle, pass it through to the context and then close the handle.
Here's an example:
```c
FILE* file = fopen(filepath, "r");
if (file == NULL) // cancel compilation, still need to dispose runtime
    return;

baranium_compiler_context_add_source(context, file);

fclose(file);
```

To clear all currently loaded source files, you can use `baranium_compiler_context_clear_sources`, which only needs the context.
```c
baranium_compiler_context_clear_sources(context);
```

## Compiling to a file
Actually compiling after adding all sources is easy.
All that is needed is the context, output file name and whether it's being compiled as a library or not.
Here's example usage code of compiling to a file named `"output.bin"`:
```c
int is_library = 0;
baranium_compiler_context_compile(context, "output.bin", is_library);
```
