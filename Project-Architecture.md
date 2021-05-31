Table of contents:

1. [Modules](#modules)
    1. [Executables](#executables)
    1. [Libraries](#libraries)
1. [Design Patterns](#design-patterns)
    1. [Dependency Injection](#dependency-injection)
1. [Game Logic](#game-logic)
    1. [Game Loop](#game-loop)
    1. [Game Objects](#game-objects)
1. [Resource Management](#resource-management)
1. [Scene Management](#scene-management)
1. [Graphics](#graphics)
1. [Scripting](#scripting)
1. [Threading Model](#threading-model)

## Modules <a name="modules"></a>

![](https://github.com/seedhartha/reone/raw/master/images/modules_v5.jpg)

Source code is organized into multiple modules, each module being on a different abstraction level. As a rule of thumb, higher-level modules must only depend on their lower-level counterparts. Circular dependencies must be avoided.

### Libraries <a name="libraries"></a>

- _libgame_ contains the game logic
- _libscene_ contains the scene management subsystem
- _libgui_ contains the GUI subsystem
- _libscript_ contains the scripting subsystem
- _libvideo_ contains the video playback subsystem
- _libgraphics_ contains the graphics subsystem
- _libaudio_ contains the audio subsystem
- _libresource_ contains the resource management subsystem
- _libcommon_ contains common utility classes and functions

## Design Patterns <a name="design-patterns"></a>

`types.h` files contain constants, enums and typedefs that do not belong to a particular class.

`*util.(h|cpp)` files contain utility functions that do not belong to a particular class.

File format handling is encapsulated in `*Reader` and `*Writer` classes.

Plurals denote classes that load, cache and provide a particular type of objects, e.g. `Resources`, `Models` and `Classes`.

### Dependency Injection <a name="dependency-injection"></a>

Recently, reone has migrated from singleton-based architecture to dependency injection. Dependencies are grouped in `*Services` classes, one per module. Each `*Services` class is responsible for construction, initialization and destruction of its respective module services. These services, either individual or a whole group, are later constructor-injected into target classes.

## Game Logic <a name="game-logic"></a>

`Game` class is the entry point to the game logic. It contains the main game loop and behaves as both a facade and a service provider.

### Game Loop <a name="game-loop"></a>

![](https://github.com/seedhartha/reone/raw/master/images/mainloop_v1.jpg)

Main game loop follows a typical "handle input, update, render" pattern. `Game` delegates input handling and updates to instances of `Module` and `GUI`. Rendering is delegated to `WorldRenderPipeline` and `GUI` classes.

### Game Objects <a name="game-objects"></a>

![](https://github.com/seedhartha/reone/raw/master/images/objects_v1.jpg)

All game objects inherit from either the `Object` or the `SpatialObject` class. Spatial objects have position and orientation, and optionally have a scene node associated with them.

Game objects are instantiated from blueprints (aka templates).

## Resource Management <a name="resource-management"></a>

Game resources are typically identified by a ResRef (16 characters long string) and a ResType. Resources can be loaded from archives (BIF, ERF, RIM and MOD files) and directories (e.g., Override). When a resource is loaded from directory, its ResRef is derived from its filename, and its ResType is derived from its extension.

`Resources` class contains a prioritized list of resource providers, that is queries by ResRef and ResType. Resource providers are registered by the `Game` class, depending on the game being run. `Resources` provides 2DA/GFF files or raw data. These are later processsed by a higher-level entity, e.g. `Models`, `Scripts` and etc. 

`2DA` and `GFF` files are particularly interesting, being the building blocks of the game logic. These are analogous to a CSV and a JSON file respectively.

## Scene Management <a name="scene-management"></a>

reone uses a scene graph to manage drawable objects and their relations. Particularly, scene graph is responsible for the draw order, dynamic lighting, dynamic shadows, particle system, grass, lens flares and etc.

`Area` adds room and object models to `SceneGraph` as root scene nodes. Each frame `SceneGraph` extracts meshes, lights and emitters from root scene nodes. Prior to rendering, these are grouped and sorted by their distance to the camera.

## Graphics <a name="graphics"></a>

reone comes with a custom rendering engine based on SDL 2 and OpenGL 3.3. Rendering is shader-based and multi-pass.

Prior to rendering a particular model, a corresponding shader must be activated, together with a set of uniforms, that are used to parametrize shaders. Shaders are defined in the `Shaders` class.

Render passes are encapsulated in `*RenderPipeline` classes.

## Scripting <a name="scripting"></a>

NCS scripts are loaded by `NcsReader`s into `ScriptProgram`s and are executed by `ScriptExecution`s.

Scripts access the game logic through engine routines, which are defined per game in the `Routines` class. These routines mirror functions found in `nwscript.nss` files.

## Threading Model <a name="threading-model"></a>

Currently, reone uses only two threads: one for the main game loop, and the other one for audio playback. `AudioPlayer` class is responsible for thread synchronization.

In the future, game logic execution should be delegated to the thread pool.