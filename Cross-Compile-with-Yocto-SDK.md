Cross-compiling and remote debugging for Gumstix COMs right on your workstation is the desired method to do application development. This article describes how to obtain, install and use the cross development kit - Yocto SDK.
For the full length reference of the Yocto Project development environment, take a look at the [Yocto Project Application Developer's Guide](http://www.yoctoproject.org/docs/1.7.1/adt-manual/adt-manual.html).

## Installing Yocto SDK with Gumstix sysroot
You can download the SDK from [Gumstix website](http://gumstix-yocto.s3.amazonaws.com/sdk.sh). It is built based on the `gumstix-console-image`. It contains the same tool-chains used to build the image.

Pro Tip: You can run `bitbake gumstix-console-image -c populate_sdk` to create your own SDK.

###Download the SDK:
You can grab the latest SDK from [here](http://gumstix-yocto.s3.amazonaws.com/sdk.sh). Choose the SDK based on the image you are targeting. For example, if you are developing on the Gumstix XFCE desktop image, make sure to download the SDK that corresponds to it.  

###Install the SDK
```
$ .poky-glibc-x86_64-gumstix-console-image-cortexa8hf-vfp-neon-toolchain-1.7.2.sh
Enter target directory for SDK (default: /opt/poky/1.7.2):
```

###Compile Hello World
Firstly, source the SDK environment file found in your install directory:
```
$ source environment-setup-cortexa8hf-vfp-neon-poky-linux-gnueabi
```

Let's create an empty file `helloworld.c` and paste the following in:
```
#include <stdio.h>
int main(void)
{
   printf ("Hello World!\n");
   return 0;
}
```

Now we can compile it:
```
$ make helloworld
```

You should notice the output binary.
```
$ ls
helloworld  helloworld.c
```

###Start Remote Debug
Copy the binary over to your Gumstix COM:
```
$ scp helloworld root@overo.local:/usr/bin/helloworld
```

Start the GDB server on your COM:
```
root@overo:~# gdbserver localhost:2345 /usr/bin/helloworld

Process /usr/bin/helloworld created; pid = 1896
Listening on port 2345
```

From your host machine (workstation), you can run cross-gdb:
```
$ arm-poky-linux-gnueabi-gdb helloworld
```

If `arm-poky-linux-genuabi-gdb` is not found, be sure to source the SDK environment file again.

### Connect to the Remote GDB Server
Now you can connect GDB to the GDB Server running on the COM. Type the following command from GDB using your COM's IP address:
```
(gdb) target remote 192.168.1.125:2345
```
### Use the Remote Debugger
We can put a breakpoint at `main()`:
```
(gdb) break main
Breakpoint 1 at 0x82f4: file helloworld.c, line 4.
```

It will then stop at main():
```
(gdb) continue
continue
Continuing.

Breakpoint 1, main () at helloworld.c:4
4          printf ("Hello World!\n");
(gdb) 
```

###References
* [Yocto Developer's Manual - Debugging With the GNU Project Debugger (GDB) Remotely](http://www.yoctoproject.org/docs/1.7/dev-manual/dev-manual.html#platdev-gdb-remotedebug-setup)