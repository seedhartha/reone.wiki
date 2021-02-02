Table of contents:

1. [Character Generation](#chargen)
    1. [Attributes](#cg-attributes)
2. [Combat](#combat)
    1. [Formulas](#combat-formulas)
    2. [Animations](#combat-animations)
        1. [Generic](#ca-generic)
        2. [Melee](#ca-melee)
        3. [Cinematic Melee](#ca-cinematic-melee)
        4. [Blasters](#ca-blasters)
        5. [Feats](#ca-feats)
3. [SWTOR](#swtor)
    1. [Animation Format](#swtor-anim-format)
        1. [File Layout](#swtor-af-file-layout)
        2. [File Header](#swtor-af-file-header)

# Character Generation <a name="chargen"></a>

## Attributes <a name="cg-attributes"></a>

Recommended abilities, class skills and saving throws are defined per class in 2DA tables referenced by _classes.2da_. 

# Combat <a name="combat"></a>

## Formulas <a name="combat-formulas"></a>

## Animations <a name="combat-animations"></a>

Animation names consist of four characters:

1. Animation group: "g", "m", "c", "b" or "f"
2. Weapon type: 1-9
3. Animation type: "w", "r", "a", "g", "p" or "d"
4. Animation variant: 1-6 

Weapon types:

|Ordinal|Description|
|-|-|
|1|Stun baton|
|2|Sword|
|3|Double-bladed sword|
|4|Dual swords|
|5|Blaster pistol|
|6|Dual pistols|
|7|Blaster rifle|
|8|Hand-to-hand|
|9|Heavy weapon|

Animation types:

|Letter|Description|
|-|-|
|w|drawing a weapon|
|r|ready|
|a|attacking|
|g|dodging an attack|
|p|parrying an attack|
|d|taking damage|

### Generic <a name="ca-generic"></a>

- g?w?
- g?r?
- g?a?
- g?g?
- g?d?

### Melee <a name="ca-melee"></a>

These animations are used when combatants are fighting each other, but only attacker is wielding a melee weapon.

- m?a?
- m?g?
- m?d?

### Cinematic Melee <a name="ca-cinematic-melee"></a>

These animations are used when both combatants are wielding a melee weapon.

- c?a?
- c?p?
- c?d?

### Blasters <a name="ca-blasters"><a/>

- b?a?

### Feats <a name="ca-feats"></a>

These animations are used when attacker is using a feat. Animation variant depends on the feat being used:

|Ordinal|Feat|
|-|-|
|1|Critical Strike / Sniper Shot|
|2|Flurry / Rapid Shot|
|3|Power Attack / Power Blast|

- f?a?
- f?p?
- f?d?

# SWTOR <a name="swtor"></a>

## Animation Format <a name="swtor-anim-format"></a>

SWTOR animations are stored in JBA files, one animation per file.

### File Layout <a name="swtor-af-file-layout"></a>

1. File Header
2. Padding, 168 bytes
3. Unknown data region with float values at E0h, 48 bytes per bone, presumably position and orientation ranges
4. Number of bones
5. Unknown data region with uint32 values, presumably number of keyframes per bone
6. Unknown data region with uint32 values, presumably keyframes (48-bit quaternion + optional 32-bit translation)
7. Unknown data region with bitmasks (00h,80h), presumably indicates translations in keyframes
8. Marker from the file header
9. Three float values
10. Padding, 36 bytes
11. Number of keyframes
12. Padding, 4 bytes
13. Number of keyframes
14. Padding, 160 bytes
15. Unknown data region with float values, presumably keyframe timestamps, but can be filled with 0
16. Number of bones
17. Four uint32 values, presumably offsets
18. uint32 bone indices (0-based)
19. uint32 bone offsets
20. Null-terminated bone names
21. Padding (?)

### File Header <a name="swtor-af-file-header"></a>

|Offset (h)|Type|Description|Values|
|-|-|-|-|
|00|uint32|Magic number|0|
|04|float|Animation length (?)|N/A|
|08|uint32|Marker (?)|41700000h,41F00000h|
|0C|uint32|Unknown|1,2|
|10|uint32[2]|Unknown|0|
|18|uint32|Number of bones|N/A|
|1C|uint32|Unknown|0|
|20|uint32|Unknown|0FFFFFFFh|
|24|uint32[2]|Unknown|0|
|2C|uint32[3]|Unknown|N/A|