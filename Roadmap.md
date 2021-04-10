Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

The end goal is to enable the engine to run KotOR and TSL from beginning to end, with identical or better experience compared to the vanilla engine.

The intermediate goal, aka version 1.0, is to implement the most fundamental engine subsystems and game mechanics, to the point where the first game is completable, excluding the minigames.

## Milestones

### Release 0.17

- [x] Performance: instanced text rendering
- [x] Graphics: grass
- [x] ERF/MOD writer
- [x] Creature perception
- [x] Rewrite combat to be driven by the AI script
- [x] GUI: 3D model and stats on character screen
- [x] GUI: character and item stats on equipment screen
- [x] JSON to TLK converter
- [x] Tool to unwrap audio files (WAV inside MP3 or MP3 inside WAV)
- [ ] GUI: party inventory
- [ ] Game saves

### Release 1.0

- [ ] Critical threat
- [ ] Dual wielding: second attack, penalties
- [ ] Game difficulty
- [ ] Encounters
- [ ] Item properties
- [ ] Feats
- [ ] Force Powers
- [ ] Grenades
- [ ] Stores
- [ ] Mines
- [ ] Workbenches
- [ ] Stealth
- [ ] Body bags
- [ ] Footsteps: particles, sounds
- [ ] Listening patterns
- [ ] GUI: confirm dialog
- [ ] GUI: journal
- [ ] GUI: messages
- [ ] GUI: options
- [ ] GUI: pulsating controls
- [ ] GUI: loading screen hints
- [ ] GUI: map "fog of war"
- [ ] Graphics: lighting emitters
- [ ] Graphics: lens flares
- [ ] Graphics: danglymeshes
- [ ] Graphics: decals
- [ ] Performance: replace Dijkstra pathfinding with A*
- [ ] Performance: static geometry batching
- [ ] Performance: use pregenerated AABB trees for collision detection

## Post-1.0

### Planned

- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak

### Considered

- Vanilla saved games support
- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Real-time combat

## Technical Debt

- Replace deprecated FFmpeg calls with alternatives
- Integrate libs3tc into librender
- Use Boost.Process to create a child process in the launcher