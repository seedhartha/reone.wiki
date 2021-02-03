Table of contents:

1. [Animation Format](#anim-format)
    1. [File Layout](#af-file-layout)
    2. [File Header](#af-file-header)
    3. [Node Header](#af-node-header)
    4. [Bone Constraints](#af-bone-constraints)
    5. [Node Data](#af-node-data)
    6. [Keyframe Header](#af-keyframe-header)
    7. [Bone Header](#af-bone-header)
    8. [Notes](#af-notes)

# Animation Format <a name="anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

Here and below, "aligned at 128-byte boundary" means that the section in question must start at offsets like 80h, 100h, 180h and so on.

## File Layout <a name="af-file-layout"></a>

1. File Header
2. Node Header, one per node
3. Padding (?), 4 bytes per node
4. Bone Constraints
5. Node Data, one per node
6. Keyframe Header
7. Bone Header

## File Header <a name="af-file-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Magic number (?)|0|
|04|float|1|Animation length|N/A|
|08|float|1|FPS|15.0,30.0|
|0C|uint32|1|Number of nodes|1-20|
|10|uint32|2|Unknown|0|
|18|uint32|1|Number of bones|N/A|
|1C|uint32|1|Unknown|0|
|20|uint32|1|Unknown|0FFFFFFFh|
|24|uint32|1|Unknown|0|

## Node Header <a name="af-node-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Unknown count|N/A|
|04|uint32|1|Size of the Node Data structure|N/A|

## Bone Constraints <a name="af-bone-constraints"></a>

This section is aligned at 128-byte boundary. It contains exactly 12 float values per bone. Presumably, these are bone constraints, i.e. minimum position, maximum position, minimum rotation and maximum rotation, where rotation is a unit quaternion minus the W component.

## Node Data <a name="af-node-data"></a>

This section is aligned at 128-byte boundary.

Keyframe Layout field contains four integer values per bone, where, presumably, the second value represents a number of orientation poses and the fourth value represents a number of translation poses (optional). This is untested.

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|4 * number of bones|Keyframe Layout|N/A|
|N/A|uint16|N/A|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|

## Keyframe Header <a name="af-keyframe-header"></a>

This section is aligned at 128-byte boundary.

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Unknown|0|
|04|float|1|FPS|15.0/30.0|
|08|float|12|Unknown|N/A|
|38|uint32|1|Number of keyframes|N/A|
|3C|uint32|1|Unknown|0|
|40|uint32|1|Number of keyframes|N/A|
|44|uint32|1|Unknown|0|
|48|uint16|Unknown|Unknown|N/A|

## Bone Header <a name="af-bone-header"></a>

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|1|Unknown|N/A|
|08|uint32|1|Unknown|00000014h|
|0c|uint32|2|Unknown|N/A|
|14|uint32|number of bones|Bone indices|0-N|
|N/A|uint32|number of bones|Offsets into the names array|N/A|
|N/A|char|N/A|Null-terminated bone names|N/A|

## Notes <a name="af-notes"></a>

Correlation of number of keyframes with the size of the data section at 48h into the Keyframe Header:

|Number of keyframes|Section size|
|-|-|
|2|24 (2*10)|
|3|36 (3*10+2)|
|21|216 (21*10+2)|
|26|264 (26*10)|
|33|336 (33*10+2)|
|28|284 (28*10)|
|41|416 (41*10+2)|