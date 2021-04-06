Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

The end goal is to enable the engine to run KotOR and TSL from beginning to end, with identical or better experience compared to the vanilla engine.

The intermediate goal, aka version 1.0, is to implement the most fundamental engine subsystems and game mechanics, to the point where the first game is completable, excluding the minigames.

## Milestones

### Release 0.17

- [x] Performance: instanced text rendering
- [x] Graphics: grass
- [x] ERF/MOD writer
- [x] Creature perception
- [x] Rewrite combat to be based on "k_ai_master" script
- [ ] GUI: 3D model and stats on character screen
- [ ] GUI: character and item stats on equipment screen
- [ ] GUI: portrait and skill ranks on abilities screen
- [ ] GUI: party inventory
- [ ] Game saves

### Release 1.0

- [ ] Encounters
- [ ] Game difficulty
- [ ] Feats
- [ ] Item properties
- [ ] Force Powers
- [ ] Grenades
- [ ] Listening patterns
- [ ] Stores
- [ ] Mines
- [ ] Body bags
- [ ] Workbenches
- [ ] Stealth
- [ ] GUI: confirm dialog
- [ ] GUI: journal
- [ ] GUI: messages
- [ ] GUI: pulsating controls
- [ ] GUI: map "fog of war"
- [ ] GUI: loading screen hints
- [ ] Graphics: decals
- [ ] Performance: replace Dijkstra pathfinding with A*
- [ ] Performance: use pregenerated AABB trees for collision detection

## Post-1.0

### Planned

- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak
- [ ] Graphics: lens flares
- [ ] Graphics: danglymesh
- [ ] GUI: options
- [ ] Performance: static geometry batching

### Considered

- Vanilla saved games support
- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Real-time combat

## Technical Debt

- Replace deprecated FFmpeg calls with alternatives
- Integrate libs3tc into librender
- Use Boost.Process to create a child process in the launcher
- Move local variable storage from Game into ScriptObject
- Move RunScriptVar from Game into ExecutionContext
- In GUI classes bind controls at startup (?)