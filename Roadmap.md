Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

The end goal is to enable the engine to run KotOR and TSL from beginning to end, with identical or better experience compared to the vanilla engine.

The intermediate goal, aka version 1.0, is to implement the most fundamental engine subsystems and game mechanics, to the point where the first game is completable, excluding the minigames.

## Milestones

### Release 0.18

Focus of this release is on polishing existing features and making both Endar Spire and Taris Upper City modules completable.

- [x] Python scripts to extract and process resources
- [x] Graphics: fog
- [x] Graphics: fix shadow resolution (directional lights)
- [x] Tool to convert LIP to JSON and vice versa
- [x] Python scripts to inspect and compose LIP files
- [ ] Game saves: screenshots, metadata, objects state, global variables, etc.
- [ ] Footstep sounds
- [ ] Combat: dual wielding: second attack, penalties
- [ ] Combat: critical threat
- [ ] GUI: party inventory
- [ ] GUI: journal

### Release 1.0

ETA: Q4 2021

- [ ] Non-English language support
- [ ] Game difficulty
- [ ] Encounters
- [ ] Body bags
- [ ] Feats
- [ ] Force Powers
- [ ] Item properties
- [ ] Grenades
- [ ] Mines
- [ ] Stores
- [ ] Workbenches
- [ ] Stealth
- [ ] Listening patterns
- [ ] GUI: confirm dialog
- [ ] GUI: messages
- [ ] GUI: options
- [ ] GUI: pulsating controls
- [ ] GUI: loading screen hints
- [ ] GUI: map "fog of war"
- [ ] Graphics: lighting emitters
- [ ] Graphics: lens flares
- [ ] Graphics: footstep particles
- [ ] Graphics: lightsaber blade deformation
- [ ] Graphics: danglymeshes
- [ ] Performance: replace Dijkstra pathfinding with A*
- [ ] Performance: static geometry batching
- [ ] Performance: use pregenerated AABB trees for collision detection

## Post-1.0

### Planned

- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] Graphics: SSAO
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak

### Considered

- Vanilla saved games support
- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Real-time combat

## Technical Debt

- Consider replacing singletons with dependency injection
- Revise 3D control creation: reduce duplication, improve performance
- Integrate libtga and libs3tc into librender
- Use Boost.Process to create a child process in the launcher