> Note: openjdk source code is located in /opt/openjdk9 on my Mac OSX

# Install GDB and code sign
```
brew install gdb
```

To fix this error later: `Unable to find Mach task port for process-id 28885: (os/kern) failure (0x5).
 (please check gdb is codesigned - see taskgated(8))`, we need sign the gdb with a certificate.

## code sign GDB
When we install gdb from `brew`, Mac OSX requires the code sign for GDB.
You can follow these steps:
```
I.1 Codesigning the Debugger

The Darwin Kernel requires the debugger to have special permissions before it is allowed to control other processes. These permissions are granted by codesigning the GDB executable. Without these permissions, the debugger will report error messages such as:

Starting program: /x/y/foo
Unable to find Mach task port for process-id 28885: (os/kern) failure (0x5).
 (please check gdb is codesigned - see taskgated(8))
Codesigning requires a certificate. The following procedure explains how to create one:

Start the Keychain Access application (in /Applications/Utilities/Keychain Access.app)
Select the Keychain Access -> Certificate Assistant -> Create a Certificate... menu
Then:
Choose a name for the new certificate (this procedure will use "gdb-cert" as an example)
Set "Identity Type" to "Self Signed Root"
Set "Certificate Type" to "Code Signing"
Activate the "Let me override defaults" option
Click several times on "Continue" until the "Specify a Location For The Certificate" screen appears, then set "Keychain" to "System"
Click on "Continue" until the certificate is created
Finally, in the view, double-click on the new certificate, and set "When using this certificate" to "Always Trust"
Exit the Keychain Access application and restart the computer (this is unfortunately required)
Once a certificate has been created, the debugger can be codesigned as follow. In a Terminal, run the following command...

codesign -f -s  "gdb-cert"  <gnat_install_prefix>/bin/gdb
... where "gdb-cert" should be replaced by the actual certificate name chosen above, and should be replaced by the location where you installed GNAT.
```

source: https://gcc.gnu.org/onlinedocs/gcc-4.8.1/gnat_ugn_unw/Codesigning-the-Debugger.html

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

### Debugger tab
GDB debugger: /user/local/bin/gdb

### create .gdbinit

create a .gdbinit in current project root with the content:
```
set logging on
handle SIGSEGV nostop noprint
handle SIGUSR1 nostop noprint
handle SIGUSR2 nostop noprint
```

Add this line:
```
directory /opt/openjdk9/hotspot
```
We require it mainly because there is a bug for CDT which cannot specify the source path for us.
Otherwise you will see this error: `How to fix the error "No source file named ....`

Note: on openjdk9, I still didn't fix this. But on openjdk8u, even I don't add this line, we can successfully stop in project breakpoints.

### Environment tab
On Mac OSX, the equivalent of `LD_LIBRARY_PATH` is `DYLD_LIBRARY_PATH`.
<del>
DYLD_LIBRARY_PATH=/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/hotspot/variant-server/libjvm:/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk/lib/amd64
JAVA_HOME=/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk
CLASSPATH=.:/opt/openjdk9/build/macosx-x86_64-normal-server-slowdebug/jdk/bin:${project_classpath:hotspot-probe}
</del>


Apply and save. 

