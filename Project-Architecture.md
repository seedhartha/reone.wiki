## Modules

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/modules.jpg)

Source code is organized into modules, each module being on a different abstraction level. As a rule of thumb, higher-level modules must only depend on their lower-level counterparts. Circular dependencies must be avoided.

### Libraries

- _kotor_ contains KotOR and TSL- specific code
- _game_ contains abstract game logic
- _gui_ contains the GUI subsystem
- _scene_ contains the scene management subsystem
- _video_ contains the video playback subsystem
- _script_ contains the scripting subsystem
- _graphics_ contains the graphics subsystem
- _audio_ contains the audio subsystem
- _resource_ contains the resource management subsystem
- _common_ contains common utility classes and functions

## Design Patterns

_types.h_ files contain constants, enums and typedefs that do not belong to a particular class.

_*util.(h|cpp)_ files contain utility functions.

File format handling is encapsulated in `*Reader` and `*Writer` classes. These classes are grouped into _format_ folders.

Plurals denote classes that provide a certain type of objects, e.g. `Resources` and `Models`.

## Dependency Injection

`IocContainer` builds the dependency graph. Each module services are initialized and provided by respective `*Module` classes.

Service Locator- like `Services` is used in _game_ library to avoid passing large number of dependencies throughout class hierarchies.

## Main Game Loop

`Game` class is a facade to the game logic. It contains the main game loop.

Main game loop implements "handle input, update, render" pattern. Every frame, input handling, updates and rendering are delegated to instances of `GUI`, `Module` and `SceneGraph`.

## Scene Management

`Area` populates `SceneGraph` by root scene nodes. Every frame, leaf nodes, i.e. meshes, lights and emitters, are extracted from root scene nodes, culled, sorted and rendered by the `SceneGraph`.

## Scripting

NCS scripts are loaded by `NcsReader` into `ScriptProgram` and are executed by `ScriptExecution`.

Scripts access game logic via engine routines, which are registered per game in the `Routines` class. These routines mirror functions found in _nwscript.nss_ files.

## Threading Model

reone is single-threaded by design, to avoid common multithreading pitfalls and simplify code.