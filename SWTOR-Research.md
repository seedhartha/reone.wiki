Table of contents:

1. [Animation Format](#anim-format)
    1. [File Layout](#af-file-layout)
    2. [File Header](#af-file-header)
    3. [Node Header](#af-node-header)
    4. [Bone Constraints](#af-bone-constraints)
    5. [Node Data](#af-node-data)
    6. [Timestamp Header](#af-timestamp-header)
    7. [Bone Header](#af-bone-header)

# Animation Format <a name="anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

Here and below, "aligned at 128-byte boundary" means that the section in question must start at offsets like 80h, 100h, 180h and so on.

## File Layout <a name="af-file-layout"></a>

1. File Header
2. Node Header, one per node
3. Padding (?), 4 bytes per node
4. Bone Constraints
5. Node Data, one per node
6. Timestamp Header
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
|00|uint32|1|Index into the timestamps array (?)|N/A|
|04|uint32|1|Size of the Node Data structure|N/A|

## Bone Constraints <a name="af-bone-constraints"></a>

This section is aligned at 128-byte boundary. It contains exactly 12 float values per bone. Presumably, these are bone constraints, i.e. minimum position, maximum position, minimum rotation and maximum rotation, where rotation is a unit quaternion minus the W component.

## Node Data <a name="af-node-data"></a>

This section is aligned at 128-byte boundary.

Keyframe Layout field contains four integer values per bone, where the first value represents a number of orientation poses and the third value represents a number of translation poses (optional).

Keyframes are stored according to this layout:

- Bone 0: keyframe 0 orientation
- Bone 0: keyframe 1 orientation
- Bone 0: keyframe 0 translation (optional)
- Bone 0: keyframe 1 translation (optional)
- Bone 1: keyframe 0 orientation
- Bone 1: keyframe 1 orientation
- Bone 1: keyframe 0 translation (optional)
- Bone 1: keyframe 1 translation (optional)

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|1|Unknown|0|
|08|uint32|4 * number of bones|Keyframe Layout|N/A|
|N/A|uint16|N/A|Keyframes (48-bit quaternion + optional 32-bit translation)|N/A|

## Timestamp Header <a name="af-timestamp-header"></a>

This section is aligned at 128-byte boundary.

Data section at 48h is 4-byte aligned, i.e. if number of timestamps is odd, there are 2 additional bytes at the end.

Number of timestamps equals a sum of number of keyframes of all nodes minus 2.

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Unknown|0|
|04|float|1|FPS|15.0/30.0|
|08|float|12|Unknown|N/A|
|38|uint32|1|Number of timestamps|N/A|
|3C|uint32|1|Unknown|0|
|40|uint32|1|Number of timestamps|N/A|
|44|uint32|1|Unknown|0|
|48|uint16|3 * number of timestamps|Unknown|N/A|
|N/A|uint32|number of timestamps|Unknown|N/A|

## Bone Header <a name="af-bone-header"></a>

When two animations target the same skeleton, they have identical values at 04h, 08h and 0Ch. 

|Offset (h)|Type|Count|Description|Values|
|-|-|-|-|-|
|00|uint32|1|Number of bones|N/A|
|04|uint32|1|Unknown|N/A|
|08|uint32|1|Unknown|00000014h|
|0c|uint32|2|Unknown|N/A|
|14|uint32|number of bones|Bone indices|0-N|
|N/A|uint32|number of bones|Offsets into the names array|N/A|
|N/A|char|N/A|Null-terminated bone names|N/A|