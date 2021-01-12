Recreating a game engine as complex as KotORs is a challenging task, especially for a small number of individual contributors. Until a dedicated team of developers is formed around the project, it is important to set realistic goals, limiting the scope of the project as necessary.

Currently, the end goal, aka version 1.0, is to enable the engine to run KotOR and TSL from beginning to end, with identical experience to the original games.

The intermediate goal is to implement only the main engine subsystems and game mechanics, which would make the first game playable, but not full-featured or bug-free.

## Milestones

### Release 0.14

- [x] Collision detection: obstacle avoidance
- [ ] Sound sets
- [x] Graphics: shadow filtering
- [x] Graphics: fountain-type emitters
- [ ] Graphics: single-type emitters
- [ ] Graphics: explosion-type emitters
- [x] Graphics: bump mapping
- [x] Combat: animation variety
- [ ] Combat: sounds
- [ ] Combat: projectiles
- [ ] GUI: character
- [ ] GUI: skills
- [ ] GUI: party inventory
- [ ] GUI: sounds
- [ ] PR: gallery update

### Release 0.15

- [ ] Game pause
- [ ] Encounters
- [ ] Game saves: synchronizing variables, game objects, etc.
- [ ] Conversation: one-liners
- [ ] Conversation: computers
- [ ] GUI: quests
- [ ] GUI: map waypoints
- [ ] PR: release commentary on YouTube

### Release 0.xx

- [ ] Feats
- [ ] Force Powers
- [ ] Stores
- [ ] Body bags
- [ ] Graphics: lightsaber animation
- [ ] Graphics: animated textures
- [ ] Combat: grenades
- [ ] GUI: messages
- [ ] GUI: options

### Release 1.0

- [ ] Workbenches
- [ ] Mines
- [ ] Stealth
- [ ] Lab stations (TSL)
- [ ] Forms (TSL)
- [ ] GUI: map "fog of war"
- [ ] Minigames: swoop racing
- [ ] Minigames: turrets
- [ ] Minigames: Pazaak
- [ ] Graphics: lip sync
- [ ] Graphics: danglymesh
- [ ] Graphics: grass
- [ ] Graphics: lens flares

## Post 1.0 ideas

- Co-op multiplayer ([1](https://github.com/seedhartha/reone/discussions/4))
- Custom games support (requires de-hardcoding)

## Technical Debt

- Integrate libs3tc into librender