# This is a tutorial on how to compile DragonProxy.
This tutorial is for compiling for the command line, we assume you have [maven3](https://maven.apache.org/download.cgi) installed.

## Prerequisites
* Git installed
* Maven3 installed
* Java 8 JDK and JRE

## Instructions
1. Open a new command line / terminal window. On Windows open a Git window [download](https://git-scm.com/download/win).
2. Clone the repo by typing `git clone https://github.com/DragonetMC/DragonProxy`. 
3. Change the current directory to the repo by typing `cd DragonProxy`
4. Now change the current directory to "proxy" (`cd proxy`).
5. Finally, type `mvn package` to compile.

Done! The file is stored in the "target" folder.