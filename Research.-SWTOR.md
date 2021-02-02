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
4. Node Data regions
5. Marker from the file header
6. Three float values
7. Padding, 36 bytes
8. Number of keyframes
9. Padding, 4 bytes
10. Number of keyframes
11. Padding (?)
12. Unknown data region
13. Number of bones
14. Four uint32 values, presumably offsets
15. uint32 bone indices (0-based)
16. uint32 bone offsets
27. Null-terminated bone names
28. Padding (?)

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
|2C|uint32|3|Unknown|N/A|
|38|uint8|168|Padding (?)|0|

## Node Data <a name="af-node-data"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00h|uint32|1|Number of bones|N/A|
|04h|uint32|Unknown|Number of keyframes per bone|N/A|
|N/A|uint16|Unknown|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|