Table of contents:

1. [Modules](#modules)
    1. [Executables](#executables)
    2. [Libraries](#libraries)
2. [Design Patterns](#design-patterns)
3. [Game Loop](#game-loop)
4. [Game Objects](#game-objects)
    1. [Blueprints](#blueprints)
5. [Resource Management](#resource-management)
6. [Scripting](#scripting)
7. [Graphics](#graphics)
    1. [Models](#models)
    2. [Scene Management](#scene-management)
8. [Threading Model](#threading-model)

## Modules <a name="modules"></a>

![](https://github.com/seedhartha/reone/raw/master/images/modules.jpg)

Source code is organized into multiple modules, each module being on a different abstraction level. As a rule of thumb, higher-level modules must only depend on their lower-level counterparts. Circular dependencies must be avoided.

### Executables <a name="executables"></a>

- _reone_ is the main executable
- _reone-tools_ is the tools executable

### Libraries <a name="libraries"></a>

- _libgame_ contains the singleplayer and shared game logic
- _libgui_ contains the GUI subsystem
- _libscene_ contains the scene management subsystem
- _libscript_ contains the scripting subsystem
- _libvideo_ contains classes and functions that enable video playback
- _librender_ contains the rendering subsystem
- _libaudio_ contains the audio subsystem
- _libresource_ contains the resource management subsystem
- _libcommon_ contains common utility classes and functions

Experimental:

- _libmp_ contains the networking subsystem and the multiplayer game logic
- _libtor_ contains classes and functions that enable loading SWTOR assets

## Design Patterns <a name="design-patterns"></a>

`types.h` files contain constants and enums that are used globally and do not belong to a particular class.

Plurals denote classes that load, cache and provide a particular type of entities, e.g. `Resources`, `Models`.

File format handling is encapsulated in `*File` classes.

## Game Loop <a name="game-loop"></a>

![](https://github.com/seedhartha/reone/raw/master/images/mainloop.jpg)

Main game loop follows a typical "handle input, update, render" pattern. User input is handled exclusively during the _handle_ phase, and game logic execution - during the _update_ phase.

## Game Objects <a name="game-objects"></a>

![](https://github.com/seedhartha/reone/raw/master/images/objects.jpg)

Game objects are entities that fill the game world. All game objects inherit from either the `Object` or the `SpatialObject` class. Spatial objects have position and orientation, and optionally have a scene node associated with them.

### Blueprints <a name="blueprints"></a>

Game objects are typically instantiated from blueprints (aka templates). `*Blueprint` classes encapsulate parsing of blueprint files, e.g. UTC and UTP, and initialize the game objects.

## Resource Management <a name="resource-management"></a>

Resource management is encapsulated in the `Resources` class. Internally it has a prioritized list of resource providers, that it queries for resources by ResRef and type.

Getter functions in `Resources` return either raw data or generic structures, such as `TwoDaTable` and `GffStruct`, that need to be processed by a higher level entity.

## Scripting <a name="scripting"></a>

NCS scripts are loaded by `NcsFile`s into `ScriptProgram`s and are executed by `ScriptExecution`s.

Scripts access the game logic through engine routines, which are defined per game in the `Routines` class. These routines mirror the functions found in `nwscript.nss` files.

## Graphics <a name="graphics"></a>

reone comes with a custom rendering engine based on SDL 2 and OpenGL 3.3. Rendering is shader-based and multi-pass.

Prior to rendering a particular model, a corresponding shader must be activated, together with a set of local and global uniforms, that are used to parametrize shaders. Shaders are defined in the `Shaders` class.

Rendering passes are defined by `*RenderPipeline` classes.

### Models <a name="models"></a>

![](https://github.com/seedhartha/reone/raw/master/images/models.jpg)

Models are loaded from MDL files and have a tree-like structure, where each node has an arbitrary number of children. `ModelSceneNode` and `ModelNodeSceneNode` mirror that structure - they are, in essence, instances of `Model` and `ModelNode` respectively. `SceneNodeAnimator` is responsible for applying `Animation`s to the associated `ModelSceneNode`.

### Scene Management <a name="scene-management"></a>

Draw order and dynamic lighting are handled using a scene graph. During area load, room and object models are added to the scene graph as root scene nodes. Then, every frame, meshes and lights are extracted from the root scene nodes - transparent meshes are sorted by their distance to the camera.

## Threading Model <a name="threading-model"></a>

Currently, reone uses only two threads: one for the main game loop, and the other one for audio playback. `AudioPlayer` class is responsible for thread synchronization.

In the future, game logic execution should be delegated to the thread pool.