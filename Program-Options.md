Name | Description | Default
--- | --- | ---
game | path to game directory | N/A
dev | enable developer mode | 0
module | name of a module to load | N/A
width | window width | 800
height | window height | 600
fullscreen | enable fullscreen | 0
pbr | enable enhanced graphics mode | 0
numlights | maximum number of lights (up to 16) | 8
shadowres | shadow map resolution (1 = 1024) | 2
musicvol | music volume in percents | 85
voicevol | voice volume in percents | 85
soundvol | sound volume in percents | 85
movievol | movie volume in percents | 85
loglevel | log level | 2 
logch | log channel mask | 1
logfile | log to file | 0

### Developer Mode

Developer mode facilitates debugging of the engine. Enabling developer mode has the following consequences:

- Warp button is enabled in the main menu
- First person camera can be toggled using the V key
- Game speed can be changed using "+" and "-" keys
- Graphical features can be toggled using F1-F3

### Log Levels

- 0 - Error
- 1 - Warning
- 2 - Info
- 3 - Debug

### Log Channels

- 1 - General
- 2 - Resources
- 4 - Resources (verbose)
- 8 - Graphics
- 16 - Audio
- 32 - GUI
- 64 - Conversation
- 128 - Combat
- 256 - Script
- 512 - Script (verbose)
- 1024 - Script (very verbose)

**Note**: channels are combined with a bitwise AND, i.e. use 255 to toggle all but most verbose channels (1 | 2 | 4 | 8 | 16 | 32 | 64 | 128).