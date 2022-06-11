## General

Add a copyright notice to the beginning of each file.

In header files, use `#pragma once` instead of include guards.

In header files, prefer forward declarations to includes.

Do `using namespace` in source files, never in header files.

Arrange class members in the following order: enums, classes/structs, variables, constructors/destructors, functions, getters, setters.

Use references instead of pointers when object ownership is unchanged, and object is not nullable.

Use raw pointers when object ownership is unchanged, and object is nullable.

Use smart pointers when object ownsership is changed.

## Naming

Use Pascal case for class names, e.g. `FooBar`.

Use Camel case for function names and struct members, e.g. `fooBar`.

Use Camel case with a leading underscore for class member variables, e.g. `_fooBar`.

Prefix constants with a letter "k", e.g. `kFooBar`.

Prefix global variables with a letter "g", e.g. `g_fooBar`.

## Formatting

Use clang-format to auto-format files on save.

## Comments

Use Javadoc-style comments for class, function and variable declarations.

```cpp
/**
 * Calculates the square of a number.
 *
 * @param x number to calculate the square of 
 * @return square of a number
 */
int square(int x);
```

Use C++-style comments for code folding and implementation notes.

```cpp
// Test methods

void should_square_a_number() {
    // given
    int x = 2;

    // when
    int xx = square(x);

    // then
    assert(x == 4);
}

// END Test methods
```

## Includes

Group and arrange includes in the following order:

1. Standard library
2. Boost
3. Third-party libraries
4. Project headers that are higher in the folder hierarchy
5. Project headers that are lower in the folder hierarchy