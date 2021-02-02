Table of contents:

1. [Formulas](#formulas)
2. [Animations](#animations)
    1. [Generic](#anim-generic)
    2. [Melee](#anim-melee)
    3. [Cinematic Melee](#anim-cinematic-melee)
    4. [Blasters](#anim-blasters)
    5. [Feats](#anim-feats)

# Formulas <a name="formulas"></a>

# Animations <a name="animations"></a>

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

## Generic <a name="anim-generic"></a>

- g?w?
- g?r?
- g?a?
- g?g?
- g?d?

## Melee <a name="anim-melee"></a>

These animations are used when combatants are fighting each other, but only attacker is wielding a melee weapon.

- m?a?
- m?g?
- m?d?

## Cinematic Melee <a name="anim-cinematic-melee"></a>

These animations are used when both combatants are wielding a melee weapon.

- c?a?
- c?p?
- c?d?

## Blasters <a name="anim-blasters"><a/>

- b?a?

## Feats <a name="anim-feats"></a>

These animations are used when attacker is using a feat. Animation variant depends on the feat being used:

|Ordinal|Feat|
|-|-|
|1|Critical Strike / Sniper Shot|
|2|Flurry / Rapid Shot|
|3|Power Attack / Power Blast|

- f?a?
- f?p?
- f?d?