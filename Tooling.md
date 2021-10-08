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
- Disassemble NCS scripts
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

Extract a BIF file to a destination directory:

`reone-tools --game GAME_DIR --extract BIF_PATH --dest DEST_DIR`

Extract an ERF/RIM file to a destination directory:

`reone-tools --extract FILE_PATH --dest DEST_DIR`

Convert a 2DA, GFF, TLK or LIP file to JSON:

`reone-tools --to-json FILE_PATH`

Convert a JSON file to 2DA:

`reone-tools --to-2da FILE_PATH`

Convert a JSON file to GFF:

`reone-tools --to-gff FILE_PATH`

Convert a JSON file to TLK:

`reone-tools --to-tlk FILE_PATH`

Convert a JSON file to LIP:

`reone-tools --to-lip FILE_PATH`

Convert a TPC image to TGA/TXI:

`reone-tools --to-tga FILE_PATH`

Unwrap an audio file:

`reone-tools --unwrap FILE_PATH`

Create a RIM archive from directory:

`reone-tools --to-rim DIR`

Create an ERF archive from directory:

`reone-tools --to-erf DIR`

Create a MOD archive from directory:

`reone-tools --to-mod DIR`

Convert an ASCII PTH file to binary PTH:

`reone-tools --to-pth FILE_PATH`

Convert a binary PTH file to ASCII:

`reone-tools --to-ascii FILE_PATH`

Disassemble an NCS script file:

`reone-tools --to-pcode FILE_PATH`

Batch convert TPC images to TGA/TXI:

`@(Get-ChildItem -Filter *.tpc) | %{&"reone-tools" --to-tga $_.name}` (PowerShell)

`ls *.tpc | xargs -I{} reone-tools --to-tga {}` (Unix shell)

**Note**: same principle applies to batch processing 2DA, GFF, etc.

### Scripts <a name="usage-scripts"></a>

Extract and convert game resources:

`python extract.py`

**Note**: nwnnsscomp script (de)compiler does not work with Steam versions out of the box. To fix this, manually create registry keys `HKEY_LOCAL_MACHINE\SOFTWARE[\WOW6432Node]\BioWare\SW\KOTOR\Path` and `HKEY_LOCAL_MACHINE\SOFTWARE[\WOW6432Node]\LucasArts\KotOR2\Path`.

## Other Tools <a name="other-tools"></a>

Use Notepad++ with [Odyssey++](https://deadlystream.com/files/file/1395-odyssey/) to create and edit NSS files.

Use nwnnsscomp to compile and disassemble NCS files - DeNCS to decompile them.

Use [KotorBlender](https://github.com/seedhartha/kotorblender) in combination with MDLops/MDLedit to import & export MDL, LYT and PTH files.