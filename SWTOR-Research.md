Table of contents:

1. [Animation Format](#anim-format)
    1. [File Layout](#af-file-layout)
    2. [File Header](#af-file-header)
    3. [Bone Constraints](#af-bone-constraints)
    4. [Node Data](#af-node-data)
    5. [Keyframe Header](#af-keyframe-header)
    6. [Bone Header](#af-bone-header)
    7. [Notes](#af-notes)

# Animation Format <a name="anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

## File Layout <a name="af-file-layout"></a>

1. File Header
2. 80h: bone constraints, 48 bytes per bone, aligned to a 128-byte boundary
3. Node Data, one per node
4. Anchor value found in the File Header
5. Keyframe Header
6. Bone Header
7. Padding (?)

## File Header <a name="af-file-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Magic number (?)|0|
|04|float|1|Animation length|N/A|
|08|uint16|1|Unknown|0|
|0A|uint16|1|Anchor value|4170h, 41F0h|
|0C|uint32|1|Number of nodes|1,2|
|10|uint32|2|Unknown|0|
|18|uint32|1|Number of bones|N/A|
|1C|uint32|1|Unknown|0|
|20|uint32|1|Unknown|0FFFFFFFh|
|24|uint32|2|Unknown|0|
|2C|uint32|1|Bitmask1 (?)|N/A|
|30|uint32|3|Unknown|N/A|

## Bone Constraints <a name="af-bone-constraints"></a>

Data section at offset 80h contains exactly 12 float values per bone. Presumably, these are bone constraints, i.e. minimum position, maximum position, minimum rotation, maximum rotation, where rotation is a unit quaternion without a real part.

## Node Data <a name="af-node-data"></a>

Presumably, "keyframes layout" section contains four numbers per bone, where the second number represents orientation and the fourth number represents translation.

Keyframes of the last node end with the anchor value found in the File Header. Keyframes of other nodes are aligned to a 128-byte boundary.

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|4 * number of bones|Keyframes layout|N/A|
|N/A|uint16|N/A|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|

## Keyframe Header <a name="af-keyframe-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|12|Unknown|N/A|
|30|uint32|1|Number of keyframes|N/A|
|34|uint32|1|Unknown|0|
|38|uint32|1|Number of keyframes|N/A|
|3C|uint8|Unknown|Unknown|N/A|

## Bone Header <a name="af-bone-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|4|Unknown|N/A|
|14|uint32|number of bones|Bone indices|0-N|
|N/A|uint32|number of bones|Offsets into the names array|N/A|
|N/A|char|N/A|Null-terminated bone names|N/A|

## Notes <a name="af-notes"></a>

Correlation of number of bones with the size of the data section at 80h:

|Number of bones|End of section (h)|Section size|
|-|-|-|
|40|800|1920 (40*48)|
|43|900|2176 (45*48+16)|
|44|900|2176 (45*48+16)|
|47|980|2304 (48*48)|
|57|B80|2816 (58*48+32)|
|102|1400|4992 (104*48)|

Correlation of number of bones and number of keyframes with the size of the keyframes data section in Node Data:

|Number of bones|Number of keyframes|Section size|
|-|-|-|
|22|2|416|
|43|3|1360|
|43|33|13904|
|102|30|30364|

Correlation of number of keyframes with the size of the data section at 3Ch into the Keyframe Header:

|Number of keyframes|Section size|
|-|-|
|2|24 (2*10+4)|
|3|36 (3*10+6)|
|21|216 (21*10+6)|
|26|264 (26*10+4)|
|33|336 (33*10+6)|
|28|284 (28*10+4)|
|41|416 (41*10+6)|