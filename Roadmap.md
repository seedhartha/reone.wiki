**Due to ongoing rewrite of the game logic, much of the progress has been undone. It was not lost however, as we can still port code from the [stable](https://github.com/seedhartha/reone/tree/stable) branch.**

## Milestones

### Release 0.20

Goal is to make the Endar Spire modules completable in a stable manner.

See [Kanban board](https://github.com/seedhartha/reone/projects/3).

### Release 1.0

Goal is to make KotOR and TSL completable with identical or better experience compared to the vanilla engine.

## Functionality

Legend:

- :a: — core feature, highest priority
- :b: — major feature, high priority
- :green_square: — implemented
- :yellow_square: — partially implemented
- :red_square: — not implemented
- :grey_question: — to be confirmed

### Game Logic

- Basic module loading/rendering :green_square: :a:
- Basic character movement :green_square: :a:
- Object targeting :green_square: :a:
- Pathfinding :yellow_square: :a:
- Cursors :green_square: :a:
- Items :yellow_square: :a:
- Triggers :yellow_square: :a:
- Conversations :yellow_square: :a:
- [Script routines](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Script-Routines) :yellow_square: :a:
- [Actions](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Actions) :yellow_square: :a:
- Area sounds :yellow_square: :b:
- Party management :red_square: :b:
- Saving games :red_square: :b:
- Perception :red_square: :b:
- Skills :red_square: :b:
- Feats :red_square: :b:
- Force powers :red_square: :b:
- Combat :red_square: :b:
- [Effects](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Effects) :red_square: :b:
- Grenades :red_square: :b:
- Traps (mines) :red_square:
- Encounters :yellow_square:
- Stores :yellow_square:
- Stealth :red_square:
- Map exploration :red_square:
- Listening patterns :red_square:
- GUI screens
  - Main menu :yellow_square: :a:
  - Equipment :red_square: :a:
  - Inventory :red_square: :a:
  - Character sheet :red_square: :a:
  - Abilities :red_square: :a:
  - Character creation :red_square: :b:
  - Level up :red_square: :b:
  - Messages/feedback :red_square:
  - Journal :red_square:
  - Map :red_square:
  - Options :red_square:
  - Workbench :red_square:
  - Lab station :red_square:
  - Loading screen :red_square:
- Mini-games
  - Swoop racing :red_square:
  - Man the turrets :red_square:
  - Pazaak :red_square:
- Multiplayer :grey_question:
- Real-time combat :grey_question:

### Graphics / Scene Management

- Textures (TPC, TGA, TXI) :green_square: :a:
- Models, animations (MDL, MDX) :green_square: :a:
- Walkmeshes (WOK, DWK, PWK) :green_square: :a:
- Collision detection :green_square: :a:
- 3D picking :green_square: :a:
- Emitters :yellow_square: :a:
- Lip animations :green_square: :a:
- Danglymeshes :red_square:
- Grass :green_square:
- Fog :green_square:
- Advanced
  - Physically based rendering :green_square:
  - Cascaded shadow maps :green_square:
  - Screen-space ambient occlusion :green_square:
  - Screen-space reflections :green_square:
  - Order-independent transparency :green_square:
  - Anti-aliasing (FXAA) :green_square:

### Supporting Subsystems

- Resource management (KEY, BIF, ERF, RIM, MOD, 2DA, GFF) :green_square: :a:
- Audio playback (WAV, MP3) :green_square: :a:
- Script execution (NCS) :green_square: :a:
- GUI controls :yellow_square: :a:
- Movie playback (BIK) :green_square: