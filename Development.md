## Project architecture

![](https://images2.imgbox.com/1d/89/VZU0mRI3_o.jpg)

Source code is divided into layers, from the highest level on top (game logic) to the lowest level at the bottom (rendering, audio, scripting and networking subsystems). Each layer is represented by one or more namespaces, each namespace having access only to the layers below. _core_ namespace contains common utility functions, such as logging.

## Knowledge database

File formats:

[Bioware specification](https://nwn.wiki/pages/viewpage.action?pageId=327727)

[NCS file](http://www.nynaeve.net/Skywing/nwn2/Documentation/ncs.html)

Similar projects to use as a reference:

[xoreos](https://github.com/xoreos/xoreos)

[KotOR.js](https://github.com/KobaltBlu/KotOR.js)

[KotOR-Unity](https://github.com/rwc4301/KotOR-Unity)
