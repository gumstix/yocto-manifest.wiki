For full length instruction, take a look at the Yocto Development Manual [1].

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
