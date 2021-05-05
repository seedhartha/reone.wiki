Given the extensibility-oriented nature of reone, in some cases it may require data that is not shipped with vanilla games. This data can be put into the "Override" folder under the game directory, or the "data" folder under the engine directory.

## Physically Based Rendering

To fully utilize PBR, reone requires a way to map diffuse textures to their respective metallic and roughness parameters. This is achieved using "material.2da" file. Modify [this](https://raw.githubusercontent.com/seedhartha/reone/master/res/data/material.2da.json) file as needed, convert it to 2DA using reone-tools and put it into the "Override" folder or the "data" folder.

If metallic and roughness parameters are not defined for a particular texture, "_default" texture parameters will be used.