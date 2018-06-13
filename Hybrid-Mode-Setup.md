**In order for this to work, you MUST have DragonProxy and BungeeCord set up. You can follow the tutorial to setup DragonProxy [here](https://github.com/RednedEpic/DragonProxy/wiki/Setting-Up-DragonProxy). Follow the instructions [here](https://www.spigotmc.org/wiki/bungeecord-installation/) to setup BungeeCord.**


**It is advised that you familiarize yourself with the DragonProxy Configuration [here](https://github.com/RednedEpic/DragonProxy/wiki/Understanding-the-Configuration-File-and-Setting-it-Up) before setting up hybrid mode.**

## What is Hybrid Mode?
Hybrid mode allows for the connection of players VIA Xbox Live to BungeeCord. These players are not required to have an actual Minecraft: Java Edition account but they are required to have an Xbox Live account. This can only be configured for servers with the DragonProxy BungeeCord Plugin.

![Setup image](https://github.com/DragonetMC/DragonProxy/blob/master/screenshots/dragonproxysetup.png)

## Setting it Up
Start off by obtaining the DragonProxy BungeeCord Plugin [here](https://ci.codemc.org/job/DragonetMC/job/DragonProxy/). Select the build you'd like to download then navigate to [`plugin\bungee\target`](https://ci.codemc.org/job/DragonetMC/job/DragonProxy/lastSuccessfulBuild/artifact/plugin/bungee/target/), then download `dragonproxy-plugin-bungee-0.3.4.5-SNAPSHOT.jar
`. Now you can put that jar inside your BungeeCord plugins folder.

Now inside of the plugin configuration file, the only thing that should be there is `auth_bypass_ip: ["127.0.0.1"]`. Set this to be the IP you use to connect to DragonProxy (if you are hosting this on your local machine without port forwarding, set it to `localhost`) and this will allow Xbox accounts to join. Spigot servers running through BungeeCord need no additional setup, BungeeCord handles all of that.

In your DragonProxy configuration, change `mode: <mode>` to `mode: hybrid`. Start up DragonProxy and you should be able to join with just your Xbox Live account! 

Wrote by https://github.com/RednedEpic