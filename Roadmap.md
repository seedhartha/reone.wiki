Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

Currently, the end goal, aka version 1.0, is to enable the engine to run KotOR and TSL from beginning to end, with identical experience to the original games.

The intermediate goal is to implement only the main engine subsystems and game mechanics, which would make the first game playable, but not full-featured or bug-free.

## Milestones

### Release 0.15

- [x] Game pause
- [x] Sound sets
- [x] Mouse look
- [x] Combat: sounds
- [x] GUI: sounds
- [x] GUI: character
- [x] GUI: skills
- [x] GUI: map waypoints
- [x] Conversation: one-liners
- [x] Conversation: computers
- [x] Graphics: lightsaber animation

### Release 0.16

- [ ] GUI: party inventory
- [ ] GUI: journal
- [ ] Body bags
- [ ] Encounters
- [ ] Combat: grenades
- [ ] Game saves: synchronizing variables, game objects, etc.
- [ ] Graphics: lip sync
- [ ] PR: release commentary on YouTube

### Release 0.xx

- [ ] Feats
- [ ] Force Powers
- [ ] Stores
- [ ] Workbenches
- [ ] Mines
- [ ] Stealth
- [ ] GUI: messages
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
- [ ] Performance: room occlusion query

## Post 1.0 ideas

- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Custom games support (requires de-hardcoding)

## Technical Debt

- Replace deprecated FFmpeg calls with alternatives
- Integrate libs3tc into librender