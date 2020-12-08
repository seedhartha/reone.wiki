## Components

![](https://images2.imgbox.com/a7/5a/zS5qj7cS_o.jpg)

_reone_ is the main executable

_reone-tools_ is the tools executable

_libgame_ contains the singleplayer and shared game logic

_libmp_ contains the multiplayer game logic

_libscript_ contains the scripting subsystem

_libscene_ contains the scene management subsystem

_libgui_ contains the GUI subsystem

_libvideo_ contains the video subsystem

_librender_ contains the rendering subsystem

_libaudio_ contains the audio subsystem

_libnet_ contains the networking subsystem

_libresource_ contains the resource management subsystem

_libcommon_ contains common utility classes and functions

## Main Game Loop

![](https://images2.imgbox.com/4c/61/3mUNoWaQ_o.jpg)

Main game loop implements a typical _input_, _update_, _render_ pattern.

## Game Object Hierarchy

![](https://images2.imgbox.com/dd/f3/IhNzaCth_o.jpg)

Abstract class `Object` has an identifier and a tag, and is used by the scripting system extensively. `SpatialObject` has position and orientation, and may optionally have a scene node associated with it.

## Rendering Subsystem

![](https://images2.imgbox.com/f7/0c/HBx9Tpej_o.jpg)

We use a scene graph to handle the draw order and dynamic lighting. Each `SpatialObject` may contain a `ModelSceneNode`, which consists of multiple `ModelNodeSceneNode` and `LightSceneNode` objects. Prior to rendering a frame, scene graph extracts meshes and lights from its nodes, sorting meshes by their transparency and distance to the camera.

Rendering is done in multiple passes, those passes defined in the `WorldRenderPipeline` and `ControlRenderPipeline` classes.