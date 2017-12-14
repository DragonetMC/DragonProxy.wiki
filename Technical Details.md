TECHNICAL DETAILS (WIP)
=======================

MCPE = Minecraft: Pocket Edition clients <br />
PROXY = Dragonet Proxy <br />
REMOTE = Remote server, can either be a PC server or a PE server <br />

## The Whole Process
* 1. MCPE connects to the PROXY
* 2. PROXY accepts MCPE clients and reply login success message (LoginStatusPacket)
* 3. PROXY creates a `DownstreamSession` for MCPE 
* 4. PROXY reads the config and find out the default remote server to connect
* 5. PROXY creates a suitable implementation of `UpstreamSession`(decided by remote server type, PC or PE)
    and map it to the source `DownstreamSession`(MCPE)
* 6. `UpstreamSession` connects to REMOTE
* 7. `UpstreamSession` try to complete login process for REMOTE
* 8. `UpstreamSession` logged into REMOTE
* 9. Start translating packets between `MCPE <-> PROXY <-> REMOTE`

