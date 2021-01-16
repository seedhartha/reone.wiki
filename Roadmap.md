Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

Currently, the end goal, aka version 1.0, is to enable the engine to run KotOR and TSL from beginning to end, with identical experience to the original games.

The intermediate goal is to implement only the main engine subsystems and game mechanics, which would make the first game playable, but not full-featured or bug-free.

## Milestones

### Release 0.14

- [x] Collision detection: obstacle avoidance
- [x] Graphics: emitters
- [x] Graphics: normal maps
- [x] Graphics: bump maps
- [x] Graphics: shadow filtering
- [x] Graphics: animated textures
- [x] Combat: animation variety
- [x] Combat: projectiles
- [x] PR: gallery update

### Release 0.15

- [ ] Game pause
- [ ] Sound sets
- [ ] Combat: sounds
- [ ] Conversation: one-liners
- [ ] Conversation: computers
- [ ] GUI: sounds
- [ ] GUI: character
- [ ] GUI: skills
- [ ] GUI: party inventory
- [ ] PR: release commentary on YouTube

### Release 0.xx

- [ ] Game saves: synchronizing variables, game objects, etc.
- [ ] Body bags
- [ ] Encounters
- [ ] Feats
- [ ] Force Powers
- [ ] Stores
- [ ] Workbenches
- [ ] Combat: grenades
- [ ] Graphics: lightsaber animation
- [ ] Graphics: lip sync
- [ ] GUI: map waypoints
- [ ] GUI: quests
- [ ] GUI: messages
- [ ] GUI: options

### Release 1.0

- [ ] Mines
- [ ] Stealth
- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] GUI: map "fog of war"
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak
- [ ] Graphics: danglymesh
- [ ] Graphics: grass
- [ ] Graphics: lens flares

## Post 1.0 ideas

- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Custom games support (requires de-hardcoding)

## Technical Debt

- Replace deprecated FFmpeg calls with alternatives
- Integrate libs3tc into librender