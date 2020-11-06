Use 4 spaces for indentation.

## Naming

Use Pascal case for class names, e.g. `SampleClass`.

Use Camel case for function names and struct members, e.g. `sampleFunction`.

Use Camel case with a leading underscore for class member variables, e.g. `_sampleVariable`.

Prefix global variables with a letter "g", e.g. `g_sampleVariable`.

## Includes

Group and arrange includes in the following order:

1. Standard library
2. Boost
3. Third-party libraries
4. Project headers that are higher in the folder hierarchy
5. Project headers that are lower in the folder hierarchy

In header files, prefer forward declaration to includes.