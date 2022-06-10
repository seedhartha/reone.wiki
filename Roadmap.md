**Due to ongoing rewrite of the game logic, much of the progress has been undone. It was not lost however, as we can still port code from the [stable](https://github.com/seedhartha/reone/tree/stable) branch.**

## Milestones

### Release 0.20

Goal is to make the Endar Spire modules completable in a stable manner.

See [Kanban board](https://github.com/seedhartha/reone/projects/3).

### Release 1.0

Goal is to make KotOR and TSL completable with identical or better experience compared to the vanilla engine.

## Functionality

Legend:

- :green_square: — implemented
- :yellow_square: — partially implemented
- :red_square: — not implemented
- :blue_square: — not confirmed

#### Game Logic

- Scripting
  - [Script Routines](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Script-Routines) :yellow_square:
  - [Actions](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Actions) :yellow_square:
  - [Effects](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Effects) :yellow_square:
- Saving games :red_square:
- Listening patterns :red_square:
- Stealth :red_square:
- Map exploration :red_square:
- Multiplayer :blue_square:
- Real-time combat :blue_square:

#### Game Objects

- Modules
  - Loading :yellow_square:
- Areas
  - Loading :yellow_square:
- Creatures
  - Loading :yellow_square:
  - Movement :yellow_square:
  - Combat :red_square:
  - Feats :red_square:
  - Force powers :red_square:
  - Grenades :red_square:
- Placeables
  - Loading :yellow_square:
- Doors
  - Loading :yellow_square:
- Items
  - Loading :yellow_square:
  - Item properties :red_square:
- Triggers
  - Loading :yellow_square:
  - Traps (mines) :red_square:
- Waypoints
  - Loading :yellow_square:
- Sounds
  - Loading :yellow_square:
- Encounters
  - Loading :yellow_square:
- Stores
  - Loading :yellow_square:

#### GUI Screens

- Feedback :red_square:
- Journal :red_square:
- Workbench :red_square:
- Lab station :red_square:

#### Mini-games

- Swoop racing :red_square:
- Man the turrets :red_square:
- Pazaak :red_square:

#### Supporting subsystems

- Graphics / scene management
  - Texture loading (TPC, TGA, TXI) :green_square:
  - Model loading (MDL, MDX) :green_square:
  - Walkmesh loading (WOK, DWK, PWK) :green_square:
  - Animations :green_square:
  - Lip animations :green_square:
  - Emitters :yellow_square:
  - Danglymeshes :red_square:
  - Physically based rendering :green_square:
  - Screen-space reflections :green_square:
  - Order-independent transparency :green_square:
  - Anti-aliasing (FXAA) :green_square:
  - Cursors :yellow_square:
- GUI :yellow_square:
- Scripting (NCS) :green_square:
- Movies (BIK) :green_square:
- Audio (WAV, MP3) :green_square:
- Resource management (KEY, BIF, ERF, RIM, MOD, 2DA, GFF) :green_square: