Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

The end goal is to enable the engine to run KotOR and TSL from beginning to end, with identical or better experience compared to the vanilla engine.

The intermediate goal, aka version 1.0, is to implement the most fundamental engine subsystems and game mechanics, to the point where the first game is completable, excluding the minigames.

## Milestones

### Release 0.20

ETA: July 2021

General goals:

- Fix combat
- Refactor GUI: control binding
- Improve compilation time using precompiled headers and forward declaration
- Ensure that "end_m01aa" and "end_m01ab" are stable
- Ensure that "tar_m02aa" and "tar_m02ab" are playable

Features:

- [ ] Gold
- [ ] Body bags
- [ ] Game difficulty
- [ ] Saves: metadata, object stats, local variables, actions
- [ ] GUI: party inventory
- [ ] GUI: journal
- [ ] Performance: replace Dijkstra pathfinding with A*

### Release 1.0

ETA: Q4 2021

- [ ] Encounters
- [ ] Feats: actions, bonuses
- [ ] Force Powers: actions
- [ ] Item properties
- [ ] Grenades
- [ ] Mines
- [ ] Stores
- [ ] Workbenches
- [ ] Stealth
- [ ] Rumble effect
- [ ] Listening patterns
- [ ] GUI: feats (character/chargen/levelup screen)
- [ ] GUI: Force Powers (character/chargen/levelup screen)
- [ ] GUI: confirm dialog
- [ ] GUI: messages
- [ ] GUI: options
- [ ] GUI: pulsating controls
- [ ] GUI: loading screen hints
- [ ] GUI: area exploration
- [ ] Graphics: lightsaber blade deformation
- [ ] Graphics: footstep particles
- [ ] Graphics: Bezier keyframes
- [ ] Performance: use pregenerated AABB trees for collision detection

## Post-1.0

### Planned

- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] Graphics: SSAO ([1](https://learnopengl.com/Advanced-Lighting/SSAO))
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak
- [ ] Credits (endgame)

### Considered

- Controller support ([1](https://github.com/seedhartha/reone/issues/39))
- Real-time combat ([1](https://deadlystream.com/topic/8542-reone-kotor-engine-recreation/?do=findComment&comment=81679))
- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))

## Technical Debt

- Fix Coverity Scan build
- Refactor GUI classes to use control binding
- Use forward declaration to improve compilation speed
- Use Boost.Process to create a child process in the launcher