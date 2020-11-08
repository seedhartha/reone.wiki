reone multiplayer implements a client-server pattern. Most of the game logic, including scripts, is managed on the server side. Clients communicate with the server, sending their local state changes and receiving the global state.

Note: multiplayer is not available in release version 0.9.0 – it is scheduled for version 0.11.0.

## Setup

Starting a multiplayer session: `reone --server`

Joining a multiplayer session: `reone --join IP_ADDRESS`

## Mechanics

When in the server mode, a host can either start a new game or load a saved one. Clients, joining a multiplayer session, are placed into the spectator mode until a module is loaded and they're assigned a character to control.

Character assignment happens automatically: players take control of the first available party member. If all party members are taken, players remain in the spectator mode, and can explore the current area using a free-roam camera. The host can override character assignments using a console command.

Players have a shared inventory, but each player can only change its own equipment.

Conversations are presented equally to all players. However, only the party leader is able to choose replies.

Players can communicate with each other using a console command. Chat messages are displayed in a special region on screen.

## Console Commands

Say the text in quotation marks: `"MESSAGE"`

Assign a party member to a player, where `PARTY_MEMBER_INDEX` is a number between 0 and 2, and `PLAYER` is a player name: `assign PARTY_MEMBER_INDEX PLAYER`