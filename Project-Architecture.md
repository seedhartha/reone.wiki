## Modules

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/modules.jpg)

Source code is organized into modules, each module being on a different abstraction layer. More abstract modules must only depend on the less abstract. Circular dependencies must be avoided.

### Applications

- _reone_ is the engine
- _launcher_ configures and launches the engine
- _toolkit_ launches [tools](https://github.com/seedhartha/reone/wiki/Tooling)

### Libraries

- _tools_ contains tools implementations and supporting code
- _game_ contains the game logic
- _gui_ contains the GUI subsystem
- _scene_ contains the scene management subsystem
- _movie_ contains the movie playback subsystem
- _script_ contains the scripting subsystem
- _graphics_ contains the graphics subsystem
- _audio_ contains the audio subsystem
- _resource_ contains the resource management subsystem
- _system_ contains common utility classes and functions

## Memory Model

Smart pointers are preferable to raw pointers. Pre-allocation is preferable to allocating memory every frame.

## Thread Model

reone is single-threaded by design, to avoid common multithreading pitfalls and simplify code.

## Design Patterns

_types.h_ files contain constants, enums and typedefs that do not belong to a particular class.

_*util.(h|cpp)_ files contain utility functions.

File format handling is encapsulated in `*Reader` and `*Writer` classes. These classes are grouped into _format_ folders.

Plurals denote classes that provide a certain type of objects, e.g. `Resources` and `Models`.