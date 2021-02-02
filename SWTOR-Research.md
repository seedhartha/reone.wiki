Table of contents:

1. [Animation Format](#anim-format)
    1. [File Layout](#af-file-layout)
    2. [File Header](#af-file-header)
    3. [Bone Header](#af-bone-header)
    4. [Notes](#af-notes)

# Animation Format <a name="anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

## File Layout <a name="af-file-layout"></a>

1. File Header
2. Padding (?)
3. 80h: position and orientation ranges, 48 bytes per bone, aligned to a 128-byte boundary
4. Node Data structures
5. Marker from the File Header
6. Three float values
7. Padding, 36 bytes
8. Number of keyframes
9. Padding, 4 bytes
10. Number of keyframes
11. Padding (?)
12. Unknown data region
13. Bone Header
14. Padding (?)

## File Header <a name="af-file-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Magic number (?)|0|
|04|float|1|Animation length (?)|N/A|
|08|uint32|1|Marker (?)|41700000h,41F00000h|
|0C|uint32|1|Number of nodes|1,2|
|10|uint32|2|Unknown|0|
|18|uint32|1|Number of bones|N/A|
|1C|uint32|1|Unknown|0|
|20|uint32|1|Unknown|0FFFFFFFh|
|24|uint32|2|Unknown|0|
|2C|uint32|1|Bitmask1 (?)|N/A|
|30|uint32|3|Unknown|N/A|

## Node Data <a name="af-node-data"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|Number of bones * 4|Number of keyframes (?)|N/A|
|N/A|uint16|Unknown|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|

## Bone Header <a name="af-bone-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|4|Unknown|N/A|
|14|uint32|Equal to number of bones|Bone indices|0-N|
|N/A|uint32|Equal to number of bones|Bone offsets|N/A|
|N/A|char|N/A|Null-terminated bone names|N/A|

## Notes <a name="af-notes"></a>

Correlation of Number of bones and size of the first data section:

|Number of bones|End of section (h)|Section size|
|-|-|-|
|40|800|1920 (40*48)|
|43|900|2176 (45*48+16)|
|44|900|2176 (45*48+16)|
|47|980|2304 (48*48)|
|57|B80|2816 (58*48+32)|
|102|1400|4992 (104*48)|
