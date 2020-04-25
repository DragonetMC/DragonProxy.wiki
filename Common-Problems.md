Here are a few problems that users may run in to:

### Loopback restrictions
This only affects users on Windows 10 who are trying to join a server on the same computer as their Minecraft: Bedrock Edition instance.  
This issue can be solved easily by opening PowerShell in adminstrator mode and typing:
```ps1
CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"
```

### Authentication error: Access Token can not be null or empty

You've got DragonProxy in offline mode but the java server you're attempting to connect to requires authentication

**TODO** (but until its done, why not join our [Discord server](https://invite.gg/DragonetMC)?