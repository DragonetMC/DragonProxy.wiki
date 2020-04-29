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

## Setup
1. Download the latest build [on jenkins](https://ci.codemc.io/job/DragonetMC/job/DragonProxy/lastSuccessfulBuild/).  
2. Run DragonProxy with `java -jar DragonProxy.jar`  
3. Type 'stop' in console and edit the `config.yml` to your liking

The raw basic config options you need to change to get things running are ``remote-address`` and ``remote-port`` this is the Java server IP/Port you want to connect to on bedrock.

Then on your bedrock device type to IP of the PC running DragonProxy to join. 

If you are having trouble please refer to our [Discord](https://invite.gg/DragonetMC).

## Compiling
### Prerequisites
* [Apache Maven](https://maven.apache.org/download.cgi)  
* Java 8+  
* Git bash  

### Instructions 
1. Clone the repo: `git clone --recursive https://github.com/DragonetMC/DragonProxy`  
2. Go to the repo folder `cd DragonProxy` (or whatever you called it) 
3. Execute `mvn clean package`  
  
> The output jar can be found at `bootstrap/target/DragonProxy.jar`.