**In order for this to work, you MUST have Java 8 installed. You can obtain Java [here](https://www.java.com/en/download/)**

Create a new folder and download a DragonProxy jar from [here for release](https://github.com/DragonetMC/DragonProxy/releases) or [here for snapshot](https://ci.codemc.org/job/DragonetMC/job/DragonProxy/lastSuccessfulBuild/artifact/proxy/target/), and then follow the instructions below depending on your OS.
 #### Windows
 - Create a text file called **run.bat** and open it with a text editor such as Notepad or Notepad++. Type the text below into your **run.bat** file.
 - ``java -jar dragonproxy-x.x.x.jar``(where x.x.x is the version)
 - Double-click **run.bat** and DragonProxy will start. DragonProxy will generate all the files necessary to start applying plugins or modifying the config.
 #### macOS
 - Create a text file called **run.command** and open it with a text editor such as TextEdit or TextMate. Type the text below into your **run.command** file.
 - ``#!/bin/bash
  cd "$( dirname "$0" )"
  java -Xmx1024M -jar dragonproxy-x.x.x.jar``(where x.x.x is the version)
 - Open up Terminal and type in ``chmod a+x`` (*Warning: Do NOT hit return!*) and drag your **run.command** into the Terminal. 
 - Hit return and DragonProxy will start. DragonProxy will generate all the files necesarry to start applying plugins or modifying the config.
 #### Linux
 - Create a text file called **run.sh** and open it with a text editor such as TextEdit or TextMate. Type the text below into your **run.sh** file.
 - ``#!/bin/sh
 BINDIR=$(dirname "$(readlink -fn "$0")")
 cd "$BINDIR"
 java -jar dragonproxy-x.x.x.jar``(where x.x.x is the version)
 - Then in your default terminal application, make the file executable by either running ``chmod +x ~/DragonProxy/run.sh`` or by changing the permissions in the file's properties.
 - Then in your terminal application, type ``chmod +x ~/DragonProxy/run.sh`` to start DragonProxy. DragonProxy will generate all the files necesarry to start applying plugins or modifying the config.
#### Docker
See [https://github.com/DragonetMC/DragonProxy/blob/master/DOCKER.md](https://github.com/DragonetMC/DragonProxy/blob/master/DOCKER.md)