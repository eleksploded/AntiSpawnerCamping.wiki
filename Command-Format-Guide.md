# Command Format Guide
This page aims to explain how the config commands are written.

### Basic Commands
A good example is the command in the default config. `msg Player PlayerX PlayerY PlayerZ Spawner is SpawnerX SpawnerY SpawnerZ`. This command simply messages the player their position and the spawners position. The server output for this command was `You whisper to Player899: -185 73 5 Spawner is -186 72 4`. Commands are run as the server console, meaning they have op privileges, so you could go as far as to ban the player. 

Commands are entered to the config file in the list provided, one per line. Do not add a "/" to the command, or it will break. 

### Command Codes
**Player** - is replaced with the player's username     
**PlayerX** - is replaced with the player's X coordinate     
**PlayerY** - is replaced with the player's Y coordinate       
**PlayerZ** - is replaced with the player's Z coordinate      
**SpawnerX** - is replaced with the spawner's X coordinate      
**SpawnerY** - is replaced with the spawner's Y coordinate      
**SpawnerZ** - is replaced with the spawner's Z coordinate       