## Default Party

In Developer Mode, it is possible to load an arbitrary module from the main menu. "defaultparty" 2DA file allows users to configure the default party, associating each member slot with a creature blueprint. Modify [this](https://raw.githubusercontent.com/seedhartha/reone/master/data/mods/defaultparty.2da.json) file as needed, convert it to 2DA using reone-tools and put it into the Override directory.

## Physically Based Rendering

To fully utilize PBR, reone needs a way to map diffuse textures to their respective metallic and roughness parameters. This is achieved using "material" 2DA file. Modify [this](https://raw.githubusercontent.com/seedhartha/reone/master/data/mods/material.2da.json) file as needed, convert it to 2DA using reone-tools and put it into the Override directory.

Default metallic and roughness parameters are 0.0 and 0.5 respectively.