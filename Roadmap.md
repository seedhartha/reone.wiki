**Due to ongoing rewrite of the game logic, much of the progress has been undone. It was not lost however, as we can still port code from the [stable](https://github.com/seedhartha/reone/tree/stable) branch.**

## Milestones

### Release 0.20

Goal is to make the Endar Spire modules completable in a stable manner.

See [Kanban board](https://github.com/seedhartha/reone/projects/3).

### Release 1.0

Goal is to make KotOR and TSL completable with identical or better experience compared to the vanilla engine.

## Functionality

Legend:

- :a: — core function, highest priority
- :b: — , high priority
- :green_square: — implemented
- :yellow_square: — partially implemented
- :red_square: — not implemented
- :grey_question: — to be confirmed

### Game Logic

- Module loading/rendering :yellow_square: :a:
- Character/creature movement :yellow_square: :a:
- Conversations :yellow_square: :a:
- [Script routines](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Script-Routines) :yellow_square: :a:
- [Actions](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Actions) :red_square: :a:
- [Effects](https://github.com/seedhartha/reone/wiki/Roadmap-%E2%80%94-Effects) :red_square: :b:
- Party management :red_square:
- Combat :red_square:
- Saving games :red_square:
- Feats :red_square:
- Force powers :red_square:
- Grenades :red_square:
- Traps (mines) :red_square:
- Listening patterns :red_square:
- Stealth :red_square:
- Map exploration :red_square:
- Game objects (loading, rendering, behavior)
  - Modules :yellow_square: :gem:
  - Areas :yellow_square: :gem:
  - Creatures :yellow_square: :gem:
  - Placeables :yellow_square: :gem:
  - Doors :yellow_square: :gem:
  - Items :yellow_square: :gem:
  - Triggers :yellow_square: :gem:
  - Waypoints :yellow_square: :gem:
  - Sounds :yellow_square: :gem:
  - Encounters :yellow_square:
  - Stores :yellow_square:
- GUI screens
  - Main menu :yellow_square: :gem:
  - Loading screen :red_square:
  - Character creation :red_square: :gem:
  - Equipment :red_square: :gem:
  - Inventory :red_square: :gem:
  - Character sheet :red_square: :gem:
  - Abilities :red_square: :gem:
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

- Textures (TPC, TGA, TXI) :green_square: :gem:
- Models, animations (MDL, MDX) :green_square: :gem:
- Walkmeshes (WOK, DWK, PWK) :green_square: :gem:
- Lip animations :green_square: :gem:
- Emitters :yellow_square: :gem:
- Danglymeshes :red_square:
- Cursors :yellow_square:
- Advanced
  - Physically based rendering :green_square:
  - Screen-space reflections :green_square:
  - Order-independent transparency :green_square:
  - Anti-aliasing (FXAA) :green_square:

### Supporting Subsystems

- Resource management (KEY, BIF, ERF, RIM, MOD, 2DA, GFF) :green_square: :gem:
- Audio playback (WAV, MP3) :green_square: :gem:
- Script execution (NCS) :green_square: :gem:
- GUI controls :yellow_square: :gem:
- Movie playback (BIK) :green_square: