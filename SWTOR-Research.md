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
2. Position and orientation ranges (?), typically 48 bytes per bone
3. Node Data structures
4. Marker from the File Header
5. Three float values
6. Padding, 36 bytes
7. Number of keyframes
8. Padding, 4 bytes
9. Number of keyframes
10. Padding (?)
11. Unknown data region
12. Bone Header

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
|38|uint8|168|Padding (?)|0|

## Node Data <a name="af-node-data"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00h|uint32|1|Number of bones|N/A|
|04h|uint32|Number of bones * 16 (?)|Number of keyframes per bone|N/A|
|N/A|uint16|Unknown|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|

## Bone Header <a name="af-bone-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00h|uint32|1|Number of bones|N/A|
|04h|uint32|4|Unknown|N/A|
|14h|uint32|Equal to number of bones|Bone indices|0-N|
|N/A|uint32|Equal to number of bones|Bone offsets|N/A|
|N/A|char|N/A|Null-terminated bone names|N/A|
|N/A|uint8|Unknown|Padding|0

## Notes <a name="af-notes"></a>

Supposed correlation of Number of bones, Bitmask1 and size of section at E0h:

|Number of bones|Bitmask|Section size|
|-|-|-|
|43|0000 0110 1000 0000|48 * NB + 16|
|47|0000 0111 1000 0000|48 * (NB - 1)|
|47|0010 0101 1000 0000|48 * (NB - 1)|
|47|0000 1001 0000 0000|48 * (NB - 1)|
|47|0011 0010 1000 0000|48 * (NB - 1)|
|47|0011 1111 1000 0000|48 * (NB - 1)|