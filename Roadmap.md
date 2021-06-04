Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

The end goal is to enable the engine to run KotOR and TSL from beginning to end, with identical or better experience compared to the vanilla engine.

The intermediate goal, aka version 1.0, is to implement the most fundamental engine subsystems and game mechanics, to the point where the first game is completable, excluding the minigames.

## Milestones

### Release 0.19

- [x] Walking as party leader
- [x] Graphics: fix render order between particles and grass
- [x] Graphics: fix danglymeshes
- [x] Graphics: P2P emitters
- [x] Graphics: lightning emitters
- [x] Graphics: ambient-only lights
- [x] Graphics: fading lights
- [x] Combat: critical threat
- [x] Combat: dual wielding: second attack, penalties
- [x] Feats: loading
- [x] Force Powers: loading
- [ ] Game saves: screenshots, metadata, objects state, global variables, etc.

### Release 1.0

ETA: Q4 2021

- [ ] Game difficulty
- [ ] Encounters
- [ ] Body bags
- [ ] Feats: actions, stat bonuses
- [ ] Force Powers: actions
- [ ] Item properties
- [ ] Grenades
- [ ] Mines
- [ ] Stores
- [ ] Workbenches
- [ ] Stealth
- [ ] Listening patterns
- [ ] GUI: party inventory
- [ ] GUI: feats (character/chargen/levelup screen)
- [ ] GUI: Force Powers (character/chargen/levelup screen)
- [ ] GUI: journal
- [ ] GUI: confirm dialog
- [ ] GUI: messages
- [ ] GUI: options
- [ ] GUI: pulsating controls
- [ ] GUI: loading screen hints
- [ ] GUI: map "fog of war"
- [ ] Graphics: lightsaber blade deformation
- [ ] Graphics: footstep particles
- [ ] Graphics: Bezier keyframes
- [ ] Performance: replace Dijkstra pathfinding with A*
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

- Revise 3D control creation: reduce duplication, improve performance
- Use Boost.Process to create a child process in the launcher