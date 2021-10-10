Table of contents:

1. [Features](#features)
2. [Usage](#usage)
    1. [reone-tools](#usage-reone-tools)
    2. [Scripts](#usage-scripts)
3. [Other Tools](#other-tools)

## Features <a name="features"></a>

reone comes with a separate executable, containing tools for inspection and modification of game resources.

Features:

- Inspect and extract BIF, ERF and RIM archives
- Convert 2DA, GFF, TLK and LIP files to JSON
- Convert JSON files to 2DA, GFF, TLK and LIP
- Convert TPC images to TGA/TXI
- Assemble and disassemble NCS files
- Unwrap audio files (WAV and MP3)
- Create RIM, ERF and MOD archives from directories
- Convert binary PTH to ASCII PTH and vice versa (KotorBlender)

We also provide Python scripts to automate resource extraction and processing of extracted resources.

## Usage <a name="usage"></a>

### reone-tools <a name="usage-reone-tools"></a>

Start with adding the reone-tools directory to the system path:

`$env:PATH+="TOOLS_DIR"` (PowerShell)

`export PATH=$PATH:TOOLS_DIR` (Unix shell)

**Note**: here and below substitute `*_DIR` variables with absolute directory paths, and `*_PATH` variables with absolute file paths.

`reone-tools [arguments]`

|Arguments|Description|
|-|-|
|`--game GAME_DIR --extract BIF_PATH --dest DEST_DIR`|Extract BIF to directory|
|`--extract FILE_PATH --dest DEST_DIR`|Extract ERF/RIM to directory|
|`--to-json FILE_PATH`|Convert 2DA, GFF, TLK or LIP to JSON|
|`--to-2da FILE_PATH`|Convert JSON to 2DA|
|`--to-gff FILE_PATH`|Convert JSON to GFF|
|`--to-tlk FILE_PATH`|Convert JSON to TLK|
|`--to-lip FILE_PATH`|Convert JSON to LIP|
|`--to-tga FILE_PATH`|Convert TPC to TGA/TXI|
|`--unwrap FILE_PATH`|Unwrap audio file|
|`--to-rim DIR`|Create RIM from directory|
|`--to-erf DIR`|Create ERF from directory|
|`--to-mod DIR`|Create MOD from directory|
|`--to-pth FILE_PATH`|Convert ASCII PTH to PTH|
|`--to-ascii FILE_PATH`|Convert PTH to ASCII PTH|
|`--to-pcode FILE_PATH`|Disassemble NCS|
|`--to-ncs FILE_PATH`|Assemble NCS|

### Scripts <a name="usage-scripts"></a>

Extract and convert game resources:

`python extract.py`

## Other Tools <a name="other-tools"></a>

Use Notepad++ with [Odyssey++](https://deadlystream.com/files/file/1395-odyssey/) to create and edit NSS files.

Use [KotorTool](https://deadlystream.com/files/file/280-kotor-tool/) to compile NSS files into NCS - and [DeNCS](https://www.mediafire.com/?pg4edgsro8tn4io) to decompile NCS files.

Use [KotorBlender](https://github.com/seedhartha/kotorblender) in combination with MDLops/MDLedit to import & export MDL, LYT and PTH files.