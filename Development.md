## Project architecture

![](https://images2.imgbox.com/28/4d/tomY0yLv_o.jpg)

Source code is divided into layers: from the lowest level on top (rendering, audio and networking subsystems), to the highest level at the bottom (game logic). Each layer is represented by one or more namespaces, each namespace having access only to the lower layers. _core_ namespace contains common utility functions, such as logging.

## Knowledge database

Similar projects to use as a reference:

[xoreos](https://github.com/xoreos/xoreos)

[KotOR.js](https://github.com/KobaltBlu/KotOR.js)
