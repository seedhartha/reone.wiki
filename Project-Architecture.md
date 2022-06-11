## Legend

### Class Diagrams

1. &#9670; – object owns another object, aka composition relation
1. &#9671; – object has a reference to another object, aka aggregation relation

### Sequence Diagrams

1. &#11044; – start here

## Modules

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/modules.jpg)

Source code is organized into modules, each module being on a different abstraction layer. More abstract modules must only depend on their less abstract counterparts. Circular dependencies must be avoided.

### Executables

- _reone_ is the engine
- _reone-tools_ is used to run [tools](https://github.com/seedhartha/reone/wiki/Tooling)
- _reone-launcher_ is used to configure and launch the engine

### Libraries

- _toolslib_ contains tools implementations and supporting code
- _game_ contains the game logic
- _gui_ contains the GUI subsystem
- _scene_ contains the scene management subsystem
- _movie_ contains the movie playback subsystem
- _script_ contains the scripting subsystem
- _graphics_ contains the graphics subsystem
- _audio_ contains the audio subsystem
- _resource_ contains the resource management subsystem
- _common_ contains common utility classes and functions

## Dependency Injection

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/di.jpg)

_Services_ are encapsulated pieces of logic. We inject them into each other and into entities via constructors and setter methods.

`Services` class, together with `*Module` classes (one per engine module), build and teardown the dependency graph. References to services are then packaged into `ServicesView` and `*Services` structs.

## Main Game Loop

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/main-game-loop.jpg)

`Game` class is a facade for the game logic. It contains the main game loop, which implements "handle input, update, render" pattern. `Game` delegates input handling, updates and rendering to various controllers, game objects and GUI classes.

## Game Objects

Game objects are finite-state machines. Every frame, they execute object-specific game logic and react to outside events. A game object is responsible for initializing and updating its model and walkmesh scene nodes.

## Scene Graph

Game objects populate scene graph by root scene nodes. Every frame, leaf nodes, i.e. meshes, lights and emitters, are extracted from root scene nodes, culled, sorted and rendered by the `SceneGraph`.

## Scripting

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/scripting.jpg)

NCS scripts are loaded by `NcsReader` into `ScriptProgram` and are executed by `ScriptExecution`.

Scripts access game logic via engine routines, which are registered per game in the `Routines` class. These routines mirror functions found in _nwscript.nss_ files.

## Resource Management

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/resources.jpg)

`ResourceLayout` populates `Resources` by `IResourceProvider` objects. `Resources` scans `IResourceProvider` objects by ResRef and resource type, and returns raw data.

`Resources` does not cache. Caching is done by higher-level services, e.g. `TwoDas` and `Gffs`.

## Memory Model

Smart pointers, aka RAII, are preferable to raw pointers, aka `new`/`delete`. Pre-allocation is preferable to allocating memory every frame.

### Object Lifetime

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/objects.jpg)

## Thread Model

reone is single-threaded by design, to avoid common multithreading pitfalls and simplify code.

## Design Patterns

_types.h_ files contain constants, enums and typedefs that do not belong to a particular class.

_*util.(h|cpp)_ files contain utility functions.

File format handling is encapsulated in `*Reader` and `*Writer` classes. These classes are grouped into _format_ folders.

Plurals denote classes that provide a certain type of objects, e.g. `Resources` and `Models`.