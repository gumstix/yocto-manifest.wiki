For full length instruction, take a look at the Yocto Development Manual [1].

## Installing Yocto SDK with sysroot
Generate the SDK 
```
$ bitbake gumstix-console-image -c populate_sdk
```

Install the SDK
```
$ ./build/tmp/deploy/sdk/poky-eglibc-x86_64-gumstix-console-imge-armv7a-vfp-neon-toolchain-1.6.1.sh
Enter target directory for SDK (default: /opt/poky/1.6.1):
```

Switch to super user `sudo -i` because otherwise you can't do any file operation to modify the SDK.

Source the environment
```
$ source environment-setup-armv7a-vfp-neon-poky-linux-gnueabi
```

Create package repository configuration file
```
#repo.conf

src/gz armv7   file:////media/Build/master/build/tmp/deploy/ipk/armv7avfp-neon
src/gz duovero file:////media/Build/master/build/tmp/deploy/ipk/duovero
src/gz all     file:////media/Build/master/build/tmp/deploy/ipk/all
src/gz x86_64  file:////media/Build/master/build/tmp/deploy/ipk/x86_64-nativesdk

arch all              100
arch armv7a-vfp-neon  110
arch duovero          120
arch x86_64-nativesdk 130
```

Update the repository - note opkg-cl tool is included in the SDK
```
$ opkg-cl -f repo.conf -o /opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/ update
```

To install packages, you need to provide the full name
```
$ opkg-cl -f repo.conf -o /opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/ install libglade
Unknown package 'libglade'
Collected package 'libglade'.
Collected errors:
 * opkg_install_cmd: Cannot install package libglade.
$ opkg-cl -f repo.conf -o /opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/ list | grep libglade
libglade-2.0-0 - 2.6.4-r5 - Runtime support for the GTK+ interface builder Runtime support 
libglade-2.0-data - 2.6.4-r5 - Runtime support for the GTK+ interface builder Runtime support
libglade-2.0-dbg - 2.6.4-r5 - Runtime support for the GTK+ interface builder - Debugging files Runtime
libglade-2.0-dev - 2.6.4-r5 - Runtime support for the GTK+ interface builder - Development files

$ opkg-cl -f repo.conf -o /opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/ install libglade-2.0-0
Installing libglade-2.0-0 (2.6.4-r5) to root...
```
## Setting up Eclipse IDE for Yocto Development

Install Gumstix Yocto Project Toolchains [download]
Install Eclipse Kepler - the latest supported version
Install these plugins:
```
Linux Tools 
- Linux Tracing Toolkit
Mobile and Device Development
- C/C++ Remote Launch 
- Remote System Explorer End-user Runtime
- Remote System Explorer User Actions
- Target Management Terminal
- TCF Remote System Explorer add-in
- TCF Target Explorer
Programming Languages
- C/C++ Autotools Support
- C/C++ Development Tools
```
Install Eclipse Yocto Plug-in
Add `http://downloads.yoctoproject.org/releases/eclipse-plugin/1.6/kepler` and install the followings:
```
- Yocto Project ADT Plug-in 
- Yocto Project Bitbake Commander Plug-in
- Yocto Project Documentation plug-in
```

##Get Target Communication Framework Agent (TCF-Agent) on your Gumstix COM
TCF-Agent is a background process that runs as a systemd service and it allows Eclipse to establish a remote debug session. For debug a remote application to work, you will also need network connectivity. Note the IP address. 

## Start with Yocto Project Hello World Sample Program
Create a new project based on the Hello World from Yocto Project ADT CMake Project in  File -> New -> C Project
Configure a new connection to the target (COM) in C/C++ Remote Application from Run -> Debug Configurations. Make sure you use TCF as the protocol.

Resources
[Yocto Project ADT Introduction Video](http://vimeo.com/30557368)

[1] http://www.yoctoproject.org/docs/1.6/dev-manual/dev-manual.html#adt-eclipse
