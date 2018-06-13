TECHNICAL DETAILS (WIP)
=======================

MCPE = Minecraft: Pocket Edition clients <br />
PROXY = Dragonet Proxy <br />
REMOTE = Remote server, can either be a PC server or a PE server <br />

## The Whole Process
 - MCPE connects to the PROXY
 - PROXY accepts MCPE clients and reply login success message (LoginStatusPacket)
 - PROXY creates a `DownstreamSession` for MCPE 
 - PROXY reads the config and find out the default remote server to connect
 - PROXY creates a suitable implementation of `UpstreamSession`(decided by remote server type, PC or PE) and map it to the source `DownstreamSession`(MCPE)
 - `UpstreamSession` connects to REMOTE
 - `UpstreamSession` try to complete login process for REMOTE
 - `UpstreamSession` logged into REMOTE
 - Start translating packets between `MCPE <-> PROXY <-> REMOTE`

