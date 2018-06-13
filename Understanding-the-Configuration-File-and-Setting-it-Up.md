The configuration file for DragonProxy is set in YAML (read more about it [here](https://en.wikipedia.org/wiki/YAML) if you are unfamiliar with it). The file you will be editing is called **config.yml**.

__Be careful because certain characters in YAML (mainly TABS) will break the configuration file, if you are inexperienced with YAML, it is advised that you read about it more online.__

Your config should contain similar values as shown below:

`lang: default`\
Controls the language that DragonProxy outputs text in.

`udp_bind_ip: 0.0.0.0`\
`udp_bind_port: 19132`\
What IP and port to bind on your own machine. IP 0.0.0.0 means bind to all IP addresses available on your machine.

`proxy_type: NONE` - Can be `NONE`, `HTTPS`, or `SOCKS`\
`proxy_ip: ''`\
`proxy_port: 8080`\
Authentication Proxy details for expert users. (More on proxies [here](https://web.archive.org/web/20150226062232/http://userpages.umbc.edu/~tarr/dp/lectures/DynProxies-2pp.pdf))

`motd: '&aServer by DragonProxy'`\
The MOTD (message of the day) that will be shown on the Minecraft: Bedrock Edition server list.

`remote_server_addr: 'mc.hypixel.net'`\
`remote_server_port: '25565`\
Your remote server (Java Minecraft Server). This can be any existing Minecraft: Java Edition server.

`ping_passthrough: false`\
When set to `true`, this will relay the MOTD and player count from the remote server defined above and override the MOTD you set above.

`mode: online` - Can be `online`, `offline`, `cls` or `hybrid`. CLS mode is coming soon so it will not work currently.\
Sets the server authentication mode.
- Online mode allows you to connect to any server. 
- Offline mode only allows you to connect to cracked servers.
- CLS mode is currently non-functional but will allow you to link your Mojang and Microsoft account for easier joining.
- Hybrid mode is available for server owners who want to enable both Mojang and XBOX accounts on their server. This requires that you have the BungeeCord plugin installed and configured or that the server owner has it installed. 

`auto_login: false`\
`online_username: myUsername`\
`online_password: myPassword`\
Autologin credentials if you are alone on the proxy. This means that when joining, you will be automatically logged in with this account meaning only one player can be connected to the proxy at a time.

`cls_server: http://auth.dragonet.org`\
CLS server for authentication server. This property currently does nothing so you can just ignore it.

`authenticate_players: true`\
Authenticate player sessions with XBOX Live. Setting this to `false` means the player joining with Minecraft: Bedrock Edition does not need an XBOX Live account.

`command_prefix: '/'`\
The ingame command prefix for players, by default it's Minecraft's command prefix (a slash) but you can change this to whatever.

`max_players: 10` - Set to -1 for infinite\
Set the limit for how many players can join through the proxy at once.

`log_console: false`\
Sets if console logs should be saved in a text file (currently not working)

`log_colors: true`\
Sets if colors should be shown in the console

`log_debug: false`\
Sets if the console should display debug info. It's advised that you keep this at `false` because this can really flood your console. If you are creating plugins or modifying the proxy, this will help with finding errors and/or what is currently being processed.

`thread_pool_size: 8`\
The amount of threads that will process Minecraft: Bedrock Edition packets. Only change this if you are an advanced user and you know what you're doing. It's recommended that there at at least 8 threads but if you are using the proxy at home by yourself, you can set it to a lower value.

`disable_packet_events: true`\
Allows you to disable packet events to save performance. Only do this if you are experiencing lots of performance issues.

Wrote by https://github.com/RednedEpic