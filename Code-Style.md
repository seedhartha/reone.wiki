## General

Add a copyright notice to the beginning of each file.

Prefer to separate class/function declarations from their definitions.

Group class members by their access in the following order: `public`, `protected`, `private`. 

Arrange class members in the following order: enums, classes/structs, variables, constructors/destructors, commands, getters, setters.

Prefer to use `using namespace` in source files, never use it in header files.

## Naming

Use Pascal case for class names, e.g. `FooBar`.

Use Camel case for function names and struct members, e.g. `fooBar`.

Use Camel case with a leading underscore for class member variables, e.g. `_fooBar`.

Prefix constants with a letter "k", e.g. `kFooBar`.

Prefix global variables with a letter "g", e.g. `g_fooBar`.

## Formatting

### Indentation

Use 4 spaces for indentation.

Do not pad class/struct member names to make columns.

### Pointers and References

```cpp
void *foo(int &baz);
```

### Conditional Statements

```cpp
if (foo) {
    baz();
} else if (bar) {
    baz();
} else {
    baz();
}
```

### Switch Statement

```cpp
switch (foo) {
    case 0:
        bar();
        break;
    default:
        baz();
        break;
}
```

### Class Declaration

```cpp
class Foo {
public:
    void foo();
};
```

### Forward Declaration

```cpp
namespace foo {

class Foo;

}
```

## Includes

Group and arrange includes in the following order:

1. Standard library
2. Boost
3. Third-party libraries
4. Project headers that are higher in the folder hierarchy
5. Project headers that are lower in the folder hierarchy

In header files, prefer forward declaration to includes.