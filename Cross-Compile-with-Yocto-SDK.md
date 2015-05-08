Cross-compiling and remote debugging for Gumstix COMs right on your workstation is the desired method to do application development. This article describes how to obtain, install and use the cross development kit - Yocto SDK.
For the full length reference of the Yocto Project development environment, take a look at the [Yocto Project Application Developer's Guide](http://www.yoctoproject.org/docs/1.7.1/adt-manual/adt-manual.html).

## Installing Yocto SDK with Gumstix sysroot
You can download the SDK from [Gumstix website](http://gumstix-yocto.s3.amazonaws.com/sdk.sh). It is built based on the `gumstix-console-image`. It contains the same tool-chains used to build the image.

Pro Tip: You can run `bitbake gumstix-console-image -c populate_sdk` to create your own SDK.

###To download the SDK:
You can grab the latest SDK from [here](www.gumstix.com). Choose the SDK based on the image you are targeting. For example, if you are developing on the Gumstix XFCE desktop image, make sure to download the SDK that corresponds to it.  

###To generate the SDK by yourself:
Before you generate the SDK, please add `eclipse-debug` to `EXTRA_IMAGE_FEATURES` in `local.conf`. This will include remote debugging tools for Eclipse integration.
```
$ bitbake gumstix-console-image -c populate_sdk
```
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
$make helloworld
```

You should notice the output binary.

