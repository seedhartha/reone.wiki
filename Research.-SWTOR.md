Table of contents:

1. [Animation Format](#anim-format)
    1. [File Layout](#af-file-layout)
    2. [File Header](#af-file-header)

# Animation Format <a name="anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

## File Layout <a name="af-file-layout"></a>

1. File Header
2. Padding, 168 bytes
3. Unknown data region with float values at E0h, 48 bytes per bone, presumably position and orientation ranges
4. Number of bones
5. Unknown data region with uint32 values, presumably number of keyframes per bone
6. Unknown data region with uint32 values, presumably keyframes (48-bit quaternion + optional 32-bit translation)
7. Unknown data region with bitmasks (00h,80h), presumably indicating presence of translations in keyframes
8. Marker from the file header
9. Three float values
10. Padding, 36 bytes
11. Number of keyframes
12. Padding, 4 bytes
13. Number of keyframes
14. Padding (?)
15. Unknown data region
16. Number of bones
17. Four uint32 values, presumably offsets
18. uint32 bone indices (0-based)
19. uint32 bone offsets
20. Null-terminated bone names
21. Padding (?)

## File Header <a name="af-file-header"></a>

|Offset (h)|Type|Description|Values|
|-|-|-|-|
|00|uint32|Magic number|0|
|04|float|Animation length (?)|N/A|
|08|uint32|Marker (?)|41700000h,41F00000h|
|0C|uint32|Number of nodes (?)|1,2|
|10|uint32[2]|Unknown|0|
|18|uint32|Number of bones|N/A|
|1C|uint32|Unknown|0|
|20|uint32|Unknown|0FFFFFFFh|
|24|uint32[2]|Unknown|0|
|2C|uint32[3]|Unknown|N/A|

## Node Data <a name="af-node-data"></a>


|Offset (h)|Type|Description|Values|
|-|-|-|-|
|||||