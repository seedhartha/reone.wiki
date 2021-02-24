Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

Currently, the end goal, aka version 1.0, is to enable the engine to run KotOR and TSL from beginning to end, with identical experience to the original games.

The intermediate goal is to implement only the main engine subsystems and game mechanics, which would make the first game playable, but not full-featured or bug-free.

## Milestones

### Release 0.16

- [x] Graphics: lip sync
- [x] Graphics: physically based rendering
- [x] Graphics: dynamic room lighting
- [x] Graphics: loading RLE TGA images
- [x] Performance: instanced particle rendering
- [x] Tools: JSON to GFF converter
- [ ] GUI: party inventory

### Release 0.17

"Endar Spire - Command Module" should be made completable in this release.

- [ ] Game saves: screenshots, synchronizing variables, game objects, etc.
- [ ] Feats
- [ ] Combat: grenades
- [ ] GUI: journal
- [ ] GUI: messages

### Release 0.xx

- [ ] Body bags
- [ ] Encounters
- [ ] Force Powers
- [ ] Stores
- [ ] Workbenches
- [ ] Mines
- [ ] Stealth
- [ ] GUI: options

### Release 1.0

- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak
- [ ] GUI: map "fog of war"
- [ ] Graphics: danglymesh
- [ ] Graphics: grass
- [ ] Graphics: lens flares
- [ ] Performance: room mesh merging

## Post 1.0 ideas

- Vanilla saved games support
- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Custom games support (requires de-hardcoding)

## Technical Debt

- Replace deprecated FFmpeg calls with alternatives
- Integrate libs3tc into librender