reone provides a separate executable containing a number of tools for inspection of the game assets.

## Use Cases

Extract a BIF file to a destination directory:

`reone-tools --game GAME_DIR --extract BIF_PATH --dest DEST_DIR`

Extract an ERF/RIM file to a destination directory:

`reone-tools --extract FILE_PATH --dest DEST_DIR`

Convert a 2DA/GFF file to JSON or a TPC texture to TGA:

`reone-tools --convert FILE_PATH`

Generate a JSON file describing a game module:

`reone-tools --modprobe MODULE_NAME --game GAME_DIR --dest DEST_DIR`

## Other Resources

Use DeNCS to disassemble compiled NWScript files.

Use MDLops and NeverBlender to convert models to ASCII and import them into Blender.