Table of contents:

1. [Components](#components)
2. [Threading Model](#threading-model)
3. [Design Patterns](#design-patterns)
4. [Game Loop](#game-loop)
5. [Game Objects](#game-objects)
6. [Resource Management](#resource-management)
7. [Scripting](#scripting)
8. [Rendering](#rendering)
9. [Scene Management](#scene-management)

## Components <a name="components"></a>

![](https://images2.imgbox.com/a7/5a/zS5qj7cS_o.jpg)

- _reone_ is the main executable
- _reone-tools_ is the tools executable
- _libmp_ contains the multiplayer game logic
- _libnet_ contains the networking subsystem
- _libgame_ contains the singleplayer and shared game logic
- _libvideo_ contains the video subsystem
- _libscene_ contains the scene management subsystem
- _libgui_ contains the GUI subsystem
- _libaudio_ contains the audio subsystem
- _librender_ contains the rendering subsystem
- _libscript_ contains the scripting subsystem
- _libresource_ contains the resource management subsystem
- _libcommon_ contains common utility classes and functions

## Threading Model <a name="threading-model"></a>

Currently, reone only uses two threads: one for the main game loop, and the other one for audio playback. `AudioPlayer` class is responsible for thread synchronization.

In the future, game logic execution should be delegated to the thread pool.

## Design Patterns <a name="design-patterns"></a>

`types.h` files define constants and enums that are used universally and do not belong to a particular class.

Plurals name classes that load, cache and provide a particular type of entities, e.g. `Resources`, `Models`.

File format handling is encapsulated in `*File` classes.

## Game Loop <a name="game-loop"></a>

![](https://images2.imgbox.com/f7/e9/qTaexA1u_o.jpg)

Main game loop follows a typical "handle input, update, render" pattern. User input handling should be exclusive to the _handle_ phase, and game logic execution - to the _update_ phase.

`Game` class is the entry point to the game logic. It delegates work to the `Module` and `GUI` classes and serves as a service locator.

## Game Objects <a name="game-objects"></a>

Game objects are static and dynamic entities that shape the game world. All game objects inherit from either the `Object` or the `SpatialObject` class. Spatial objects have position and orientation, and optionally have a scene node associated with them. This is how game objects are related to each other:

* `Module`, `Area` and `Item` inherit from the `Object`
* `Creature`, `Placeable`, `Door`, `Sound`, `Waypoint`, `Trigger` and `PlaceableCamera` inherit from the `SpatialObject`
* `Module` contains a single `Area`
* `Area` contains multiple `SpatialObject`s
* `SpatialObject` contains multiple `Item`s

## Resource Management <a name="resource-management"></a>

Resource management is encapsulated inside the `Resources` class. It has a prioritized list of resource providers internally, that it queries for resources by ResRef and type.

Getter functions in `Resources` return either raw data or generic structures, such as `TwoDaTable` and `GffStruct`, that need to be processed by a higher level entity.

## Scripting <a name="scripting"></a>

NCS scripts are loaded by `NcsFile`s into `ScriptProgram`s and are executed by `ScriptExecution`s.

Scripts access the game logic through engine routines, which are defined by the `Routines` class per game. These routines mirror the functions found in `nwscript.nss` files.

## Rendering <a name="rendering"></a>

reone provides a custom rendering engine based on SDL 2 and OpenGL 3.3, making a heavy use of shaders.

Shaders are defined by the `Shaders` class. Prior to rendering a particular model, a corresponding shader must be activated, together with a set of local and global uniforms, that are used to parametrize shaders.

Rendering is done in multiple passes, those passes defined by `*RenderPipeline` classes.

## Scene Management <a name="scene-management"></a>

Draw order and dynamic lighting are handled using a scene graph. During area load, room and object models are added to the scene graph as root scene nodes. Then, every frame, meshes and lights are extracted from the root scene nodes - transparent meshes are sorted by their distance to the camera.