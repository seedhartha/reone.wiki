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

In the future, game logic execution could be delegated to the thread pool.

## Design Patterns <a name="design-patterns"></a>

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

## Scripting <a name="scripting"></a>

## Rendering <a name="rendering"></a>

## Scene Management <a name="scene-management"></a>

reone uses a scene graph to handle the draw order and dynamic lighting. During area load, room and object models are added to the scene graph as root scene nodes. Then, every frame, meshes and lights are extracted from the root scene nodes - transparent meshes are sorted by their distance to the camera.

Rendering is done in multiple passes, those passes defined by `*RenderPipeline` classes.