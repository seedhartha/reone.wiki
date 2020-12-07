## Preface

Recreating a game engine as complex as KotORs is a challenging task to say the least. It is especially so for a single person or a couple of individuals working on enthusiasm alone. That's why it is important to set realistic goals, limiting the scope of the project and dropping features as necessary.

The end goal, aka version 1.0, is being able to play KotOR and TSL from beginning to end without any compromise. However, until the project gains momentum, and it may never do, shortcuts need to be taken.

My plan, being the project lead, is to focus on features most integral to the gameplay, releasing version after version, while simultaneously improving the code quality and writing documentation for future developers.

## Milestones

### Release 0.12.0

- [ ] Effects
- [ ] Combat: damage calculation, death
- [x] Video streaming
- [x] Map
- [x] Minimap

## The Big Picture

Done:
* Resource management
* Rendering subsystem based on OpenGL 3.3
  * Skeletal animation
  * Dynamic lighting
  * Dynamic shadows
* Audio subsystem: music, voice-over, environmental sounds
* GUI subsystem
* Scripting subsystem
* Networking subsystem
* Movies
* Module loading
* Third-person controls
* Party management
* Conversations
* Pathfinding
* Game saves

To do:
* Combat: damage calculation, death
* Original user interface
  * Party inventory
  * Character screen
  * Quests
  * Skills / Feats / Force Powers
  * Messages
  * Custom character generation
  * Options menu
* Game saves: synchronizing game objects, variables, etc.
* Role-playing system: feats, Force powers, etc.
* Conversations: computers, stunts, lip sync
* Visual effects: emitters, animated textures, bump mapping
* Stores
* Item modification
* Random name generation
* Debug facilities
* Cheat codes
* Minigames
  * Swoop racing
  * Turrets
  * Pazaak