# DragonProxy

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](http://www.gnu.org/licenses/gpl-3.0)
[![Chat](https://img.shields.io/badge/chat-on%20discord-7289da.svg)](https://discord.gg/CmkxTz2)
[![Build Status](https://ci.codemc.org/buildStatus/icon?job=DragonetMC/DragonProxy)](https://ci.codemc.org/job/DragonetMC/job/DragonProxy/)

*A proxy made to allow **Minecraft: Bedrock Edition** clients to connect to **Minecraft: Java Edition** servers.*

The goal of DragonProxy is to bridge Minecraft: Bedrock Edition and Minecraft: Java Edition by allowing Bedrock clients to join Java Edition servers. 
It is, however, still in development and not everything works currently.

------

DragonProxy is a **standalone** program. It is NOT a plugin. It simply works as a proxy and requires its own directory
and configuration files.

------

### What's been done so far
The project has been undergoing a rewrite for some time, and development has recently picked up again.

- [x] RakNet broadcasting
- [x] Joining the remote server
- [x] Chat and commands support
  - [ ] Proper translation support
- [ ] Chunks
   - [x] Block translation (on the [chunks](https://github.com/DragonetMC/DragonProxy/tree/chunks) branch)
   - [ ] Block entities
   - [ ] Biome colours
- [ ] Player movement (somewhat working on the [chunks](https://github.com/DragonetMC/DragonProxy/tree/chunks) branch)
- [ ] Inventory support
  - [x] Item NBT translation (name and lore, more to come soon)
- [x] Viewing entities (on the [chunks](https://github.com/DragonetMC/DragonProxy/tree/chunks) branch)
- [x] Effects
- [ ] Block breaking / placing
- [x] Authentication (online mode)
- [x] Titles
- [x] Bossbar
- [ ] Scoreboard
- [ ] Statistics viewing (./stats)
  - [x] General
  - [ ] Items
  - [ ] Mobs

A more comprehensive TODO list will be created in an issue in the future.

### Download
No updated releases are currently available.
 - [snapshots](https://ci.codemc.org/job/DragonetMC/job/DragonProxy/lastSuccessfulBuild/): developments builds, unstable, latest features (recommended)

### Libraries used
* [NukkitX Protocol Library](https://github.com/NukkitX/Protocol)
* [MCProtocolLib by Steveice10](https://github.com/Steveice10/MCProtocolLib)