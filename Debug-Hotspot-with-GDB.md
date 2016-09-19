> Note: openjdk source code is located in /opt/openjdk9 on my Mac OSX

# Debug in CLI with GDB

Go to `/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/hotspot/variant-server/libjvm`,
You can find a script named `hotspot`. 

(Optional) `export ALT_JAVA_HOME=/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk`
```bash
$ cd /opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/hotspot/variant-server/libjvm
$ ./hotspot -gdb Main
```

# Debug in Eclipse with GDB

## download Eclipse C/C++ or CDT plugin
http://www.eclipse.org/cdt/downloads.php

## import hotspot project

Run eclipse, choose "import project -> C/C++ -> Existing Code as Makefile Project", then click Next, enter the configuration page of the project:
- Project Name is `hotspot`, you can name yours
- Existing Code Location is /opt/openjdk9/hotspot
- Toolchain is 
- Finish

Right click on hotspot project -> properties -> C/C++ General -> Paths and Symbols -> Source Location -> choose "Add Folder", add `hotspot/src` directory

## Debug configuration
Right click on hotspot project -> "Debug As -> Debug Configurations -> C/C++ Application -> New"

### Main tab
- C/C++ Application: choose /opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk/bin/java
- toggle Disable auto build

### Arguments tab
You can add any java options and arguments here. The below is mine:
```
-cp ${project_classpath:hotspot-probe} Main
```

### Environment tab
On Mac OSX, the equivalent of `LD_LIBRARY_PATH` is `DYLD_LIBRARY_PATH`.
```
DYLD_LIBRARY_PATH=/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/hotspot/variant-server/libjvm:/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk/lib/amd64
JAVA_HOME=/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk
CLASSPATH=.:/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk/bin:${project_classpath:hotspot-probe}
```
Apply and save. 

