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

- Module loading/rendering :yellow_square: :a:
- Character/creature movement :yellow_square: :a:
- Party management :red_square: :a:
- [Script routines](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Script-Routines) :yellow_square: :a:
- [Actions](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Actions) :red_square: :a:
- [Effects](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Effects) :red_square: :b:
- Saving games :red_square: :b:
- Skills :red_square: :b:
- Conversations :yellow_square: :a:
- Feats :red_square: :b:
- Force powers :red_square:
- Combat :red_square: :b:
- Grenades :red_square:
- Traps (mines) :red_square:
- Stealth :red_square:
- Map exploration :red_square:
- Listening patterns :red_square:
- Game objects (loading, rendering, behavior)
  - Modules :yellow_square:
  - Areas :yellow_square:
  - Creatures :yellow_square:
  - Placeables :yellow_square:
  - Doors :yellow_square:
  - Items :yellow_square:
  - Triggers :yellow_square:
  - Waypoints :yellow_square:
  - Sounds :yellow_square:
  - Encounters :yellow_square:
  - Stores :yellow_square:
- GUI screens
  - Main menu :yellow_square:
  - Loading screen :red_square:
  - Character creation :red_square:
  - Equipment :red_square:
  - Inventory :red_square:
  - Character sheet :red_square:
  - Abilities :red_square:
  - Level up :red_square:
  - Messages/feedback :red_square:
  - Journal :red_square:
  - Map :red_square:
  - Options :red_square:
  - Workbench :red_square:
  - Lab station :red_square:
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
- Lip animations :green_square: :b:
- Emitters :yellow_square:
- Danglymeshes :red_square:
- Advanced
  - Physically based rendering :green_square:
  - Screen-space ambient occlusion :green_square:
  - Screen-space reflections :green_square:
  - Order-independent transparency :green_square:
  - Anti-aliasing (FXAA) :green_square:
- Cursors :yellow_square:

### Supporting Subsystems

- Resource management (KEY, BIF, ERF, RIM, MOD, 2DA, GFF) :green_square: :a:
- Audio playback (WAV, MP3) :green_square: :a:
- Script execution (NCS) :green_square: :a:
- GUI controls :yellow_square: :a:
- Movie playback (BIK) :green_square: