## Project Architecture

![](https://images2.imgbox.com/14/f5/Bo0KBeSw_o.jpg)

Source code is divided into layers, from the highest level on top (game logic) to the lowest level at the bottom (rendering, audio, scripting and networking subsystems). Each layer may depend either on itself, or on the layers below it.

### Namespaces

_core_ namespace contains common utility functions (i.e., asynchronous execution, random number generation and logging).

_resource_ namespace contains code for reading, writing and managing game assets (e.g., archives, 3D models and audio files).

_render_, _audio_, _net_ and _script_ namespaces contain the rendering, audio, networking and scripting subsystems respectively.

_gui_ namespace contains the GUI subsystem, including parsing of the GUI files and control implementations.

_game_ namespace contains the game logic, including the game object hierarchy, NWScript routine implementations and particular GUI screens.

Generally, unless you are implementing new visual effects or adding support for new file formats, most of your changes would go to the _game_ namespace.

### Main Game Loop

![](https://images2.imgbox.com/4c/61/3mUNoWaQ_o.jpg)

Main game loop implements a typical _input_, _update_, _render_ pattern.

### Game Object Hierarchy

![](https://images2.imgbox.com/dd/f3/IhNzaCth_o.jpg)

Abstract class _Object_ has an identifier and a tag, and is used by the scripting system extensively. _SpatialObject_ has position and orientation, and may optionally have a scene node associated with it.

### Rendering Subsystem

![](https://images2.imgbox.com/e7/7d/Ty85I54a_o.jpg)

We use a scene graph approach to handle the draw order and dynamic lighting. Each _SpatialObject_ may contain a _ModelSceneNode_, which consists of multiple meshes and, optionally, lights. Prior to rendering a frame, those meshes are sorted by their transparency and distance to the camera.

Rendering is done in multiple passes, those passes defined in the _WorldRenderPipeline_ and _ControlRenderPipeline_ classes.

## Knowledge Database

[Game Engine Architecture](https://www.latexstudio.net/wp-content/uploads/2014/12/Game_Engine_Architecture-en.pdf)

[Modern OpenGL](https://learnopengl.com/)

File formats:

[Bioware Specification](https://nwn.wiki/pages/viewpage.action?pageId=327727)

[NCS File](http://www.nynaeve.net/Skywing/nwn2/Documentation/ncs.html)

[NWScript Language Reference](https://nwnlexicon.com/index.php?title=Main_Page)

[Animated Cameras](https://deadlystream.com/files/file/1610-jdnoas-anicam-beta-3/)

[Combat Animation](https://deadlystream.com/topic/4505-analysis-of-the-combat-animations/)

Similar projects to use as a reference:

[xoreos](https://github.com/xoreos/xoreos)

[KotOR.js](https://github.com/KobaltBlu/KotOR.js)

[KotOR-Unity](https://github.com/rwc4301/KotOR-Unity)
