Table of contents:

1. [Modules](#modules)
    1. [Executables](#executables)
    1. [Libraries](#libraries)
1. [Design Patterns](#design-patterns)
    1. [Dependency Injection](#dependency-injection)
1. [Game Logic](#game-logic)
    1. [Main Loop](#game-main-loop)
    1. [Game Objects](#game-objects)
1. [Scene Management](#scene-management)
1. [Resource Management](#resource-management)
1. [Graphics](#graphics)
1. [Scripting](#scripting)
1. [Threading Model](#threading-model)

## Modules <a name="modules"></a>

![](https://github.com/seedhartha/reone/raw/master/doc/diagram/modules.jpg)

Source code is organized into multiple modules, each module being on a different abstraction level. As a rule of thumb, higher-level modules must only depend on their lower-level counterparts. Circular dependencies must be avoided.

### Libraries <a name="libraries"></a>

- _tsl_ contains TSL-specific game logic
- _kotor_ contains KotOR-specific game logic
- _game_ contains core game logic
- _gui_ contains the GUI subsystem
- _scene_ contains the scene management subsystem
- _video_ contains the video playback subsystem
- _script_ contains the scripting subsystem
- _graphics_ contains the graphics subsystem
- _audio_ contains the audio subsystem
- _resource_ contains the resource management subsystem
- _common_ contains common utility classes and functions

## Design Patterns <a name="design-patterns"></a>

_types.h_ files contain constants, enums and typedefs that do not belong to a particular class.

_*util.(h|cpp)_ files contain utility functions.

File format handling is encapsulated in `*Reader` and `*Writer` classes.

Plurals denote classes that provide a certain type of objects, e.g. `resource::Resources` and `graphics::Models`.

## Dependency Injection <a name="dependency-injection"></a>

`di::Container` builds the dependency graph. Each module services are initialized and provided by respective `di::*Module` classes. Service Locator- like `game::Services` is used in _game_ library to avoid passing large number of dependencies throughout class hierarchies.

## Game Logic <a name="game-logic"></a>

`game::Game` class is the entry point to the game logic. It contains the main game loop and behaves as both a facade and a service provider.

### Main Loop <a name="game-main-loop"></a>

Main game loop follows a typical "handle input, update, render" pattern. `game::Game` delegates input handling and updates to instances of `game::Module` and `gui::GUI`. Rendering is delegated to `scene::WorldRenderPipeline` and `gui::GUI` classes.

### Game Objects <a name="game-objects"></a>

All game objects inherit from either the `game::Object` or the `game::SpatialObject` class. Spatial objects have position and orientation, and optionally have a scene node associated with them.

Game objects are instantiated from blueprints (aka templates).

## Scene Management <a name="scene-management"></a>

`scene::SceneGraph` renders spatial objects, does collision detection and object picking. Each frame, leafs nodes (e.g. meshes, lights, particles and grass clusters) are extracted from root scene nodes, grouped and sorted by proximity to camera.

Root nodes are added to the scene graph when area and spatial objects are loaded.

## Resource Management <a name="resource-management"></a>

Game resources are typically identified by a ResRef (16 characters long string) and a ResType. Resources can be loaded from archives (BIF, ERF, RIM and MOD files) and directories (e.g., Override). When a resource is loaded from directory, its ResRef is derived from its filename, and its ResType is derived from its extension.

`resource::Resources` class contains a prioritized list of resource providers, that is queries by ResRef and ResType. Resource providers are registered by the `game::Game` class, depending on the game being run. `resource::Resources` provides 2DA/GFF files or raw data. These are later processsed by a higher-level entity, e.g. `graphics::Models`, `script::Scripts` and etc. 

2DA and GFF classes are particularly interesting, being the building blocks of the game logic. These are analogous to a CSV and a JSON file respectively.

## Graphics <a name="graphics"></a>

reone comes with a custom rendering engine based on SDL 2 and OpenGL 3.3. Rendering is shader-based and multi-pass.

Prior to rendering a particular model, a corresponding shader must be activated, together with a set of uniforms, that are used to parametrize shaders. Shaders are defined in the `graphics::Shaders` class.

Render passes are encapsulated in `scene::*RenderPipeline` classes.

## Scripting <a name="scripting"></a>

NCS scripts are loaded by `script::NcsReader` into `script::ScriptProgram` and are executed by `script::ScriptExecution`.

Scripts access the game logic through engine routines, which are defined per game in the `script::Routines` class. These routines mirror functions found in _nwscript.nss_ files.

## Threading Model <a name="threading-model"></a>

reone is single-threaded by design, to avoid common multithreading pitfalls and simplify code.