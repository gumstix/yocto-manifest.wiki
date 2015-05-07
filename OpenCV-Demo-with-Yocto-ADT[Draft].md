Cross-compiling for Gumstix COMs right on your workstation is the desired method over natively compiling codes on the device. This article describes how to obtain, install and use the cross development kit - Yocto SDK.
For the full length reference of the Yocto Project development environment, take a look at the [Yocto Project Application Developer's Guide](http://www.yoctoproject.org/docs/1.7.1/adt-manual/adt-manual.html).

## Preparing your Gumstix COM for application development
Eclipse supports Target Communication Framework (TCF). TCF allows remote debugging as well as system resource monitoring and remote file access. TCF Agent has to be running on the target system to work. Add `eclipse-debug` to `EXTRA_IMAGE_FEATURES` in `conf/local.conf` to include it on your image. Or you can install it on your COM from Gumstix package repository by running this:

```$ smart install packagegroup-core-eclipse-debug``` 

Additionally, you can install OpenCV at this point to use it later in the example application:
```$ smart install libopencv-imgproc2.4```

Or add `opencv-core` and `opencv-imgproc` in your image before bitbaking it.

This will install the OpenCV core and the image processing library.

## Installing Yocto SDK with Gumstix sysroot
You can either download the SDK from Gumstix website or generate (`bitbake`) the SDK. The methods mentioned in this article will ensure you get the SDK that is fully compatible with the Gumstix Yocto image you are presently using. 

You can choose between the two options based on these differences: 

- Whether you download the SDK from Gumstix website or build the SDK by yourself, you will get the same set of tool-chains. This includes cross compiler, debugger, package manager, and etc...
- If you download the SDK, the only way to install extra packages (such as OpenCV development libraries) into the sysroot will be through the package manager. Currently this method does not work well. If you build your own SDK, you can simply add the libraries and packages you need into the image such as `gumstix-console-image.bb` and they will be available in your SDK. 

There are other ways to obtains the SDK. For example, you can download it from the Yocto Project website. In such case, the SDK is not fully compatible with Gumstix devices. It lacks libraries and headers specific to Gumstix Yocto image.

###To download the SDK:
You can grab the latest SDK from [here](www.gumstix.com). Choose the SDK based on the image you are targeting. For example, if you are developing on the Gumstix XFCE desktop image, make sure to download the SDK that corresponds to it.  

###To generate the SDK by yourself:
Before you generate the SDK, please add `eclipse-debug` to `EXTRA_IMAGE_FEATURES` in `local.conf`. This will include remote debugging tools for Eclipse integration.
```
$ bitbake gumstix-console-image -c populate_sdk
```

Of course, if you are developing desktop applications, build with `gumstix-xfce-image` instead of `gumstix-console-image`.

You will find the SDK installer in `build/tmp/sdk/`.

###Install the SDK
```
$ .poky-nas-glibc-x86_64-gumstix-console-image-cortexa8hf-vfp-neon-toolchain-1.7.2.sh
Enter target directory for SDK (default: /opt/poky/1.7.2):
```

### Setting up Eclipse IDE for Yocto Development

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
Add ` http://downloads.yoctoproject.org/releases/eclipse-plugin/1.7.1/kepler` and install the followings:
```
- Yocto Project ADT Plug-in 
- Yocto Project Bitbake Commander Plug-in
- Yocto Project Documentation plug-in
```

### Use the SDK with Eclipse
You will compile and remote debug a simple C++ program. The program will rotate a JPEG file. And it will be using OpenCV. 

##Create a C++ Autotools Project
In Eclipse, create a "Hello World C++ Autotools Project" based on "Yocto Project ADT Autotools Project".
Here we will cheat a little by creating a Hello World Autotools Project as the basis of our little image rotation program.

1. File -> New -> C++ Project
2. Choose "Hello World C++ Autotools Project" under "Yocto Project ADT Autotools Project". Give it a project name.
3. Check that the SDK environment variables have been properly added. Go to "Properties" of your project, and navigate to "Environment" in "C/C++ Build" menu. You should see the variables defined in the "environment-setup-cortexa8hf-vfp-neon-poky-linux-gnueabi" file from your SDK install path.
4. Update your Makefile.am to include OpenCV libary. Include the OpenCV header directories and link the libraries. Be sure to check the path matches to your install location.
```
AM_CPPFLAGS = -I/opt/poky/1.7.2/sysroots/cortexa8hf-vfp-neon-poky-linux-gnueabi/usr/include/ \
			  -I/opt/poky/1.7.2/sysroots/cortexa8hf-vfp-neon-poky-linux-gnueabi/usr/include/opencv2 \
			  -I/opt/poky/1.7.2//sysroots/cortexa8hf-vfp-neon-poky-linux-gnueabi/usr/include/opencv
AM_LDFLAGS = -lopencv_core -lopencv_imgproc -lopencv_highgui
```

You will have to regenerate Autotools scripts by running "Invoke Autoreconf" in the context menu of your project.

5. Replace "Hello World" with the following:
```
#include <opencv2/opencv.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <opencv2/highgui/highgui.hpp>

using namespace cv;
using namespace std;

Mat rotate(Mat src, double angle)
{
    Mat dst;
    Point2f pt(src.cols/2., src.rows/2.);
    Mat r = getRotationMatrix2D(pt, angle, 1.0);
    warpAffine(src, dst, r, Size(src.cols, src.rows));
    return dst;
}

int main()
{
    Mat src = imread("/home/root/lena.jpg");

    Mat dst;
    dst = rotate(src, 10);

    imwrite("/home/root/lena_rotated.jpg", dst);
    return 0;
}

```

6. Build!

##Create a C++ project
Yocto SDK support CMake and Autotools based projects only. If your project is based on either of the two, it will save a bit of manual configuration. For example, the Yocto SDK pre-configures the remote launch mode to the Legacy Remote Create Process Launcher. However we will create a simple C/C++ project. 

1. File -> New -> C++ Project
2. Choose Empty Project under Executable. Give it a project name. Make sure to choose Cross GCC as the toolchains. 
3. Click Next until you are prompted to configure the Cross GCC path and prefix
Cross compiler prefix: arm-poky-linux-gnueabi-
Cross compiler path: /opt/poky/1.6.1/sysroots/x86_64-pokysdk-linux/usr/bin/arm-poky-linux-gnueabi

4. Create a main.cpp 
This example OpenCV application will rotate the image of Lena Soderberg 10 degrees. 
```
#include <opencv2/highgui/highgui.hpp>
#include <opencv2/imgproc/imgproc.hpp>
#include <iostream>

using namespace cv;
using namespace std;

Mat rotate(Mat src, double angle)
{
    Mat dst;
    Point2f pt(src.cols/2., src.rows/2.);
    Mat r = getRotationMatrix2D(pt, angle, 1.0);
    warpAffine(src, dst, r, Size(src.cols, src.rows));
    return dst;
}

int main()
{
    Mat src = imread("/home/root/lena.jpg");

    Mat dst;
    dst = rotate(src, 10);

    imwrite("/home/root/lena_rotated.jpg", dst);
    return 0;
}

```

## Set Compiler Settings
From Project Properties, go to Settings under C/C++ Build.

Cross Settings
Prefix: arm-poky-linux-gnueabi-
Path: /opt/poky/1.6.1/sysroots/x86_64-pokysdk-linux/usr/bin/arm-poky-linux-gnueabi

Includes under Cross G++ Compiler
```
Include paths (-I)
/opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/usr/include/opencv
/opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/usr/include/opencv2
```
Libraries under Cross G++ Linker
```
Libraries (-l)
opencv_core
opencv_imgproc
opencv_highgui
```
Libraries search path (-L) under Cross G++ Linker
```
/opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/usr/lib/opencv
/opt/poky/1.6.1/sysroots/armv7a-vfp-neon-poky-linux-gnueabi/usr/lib/opencv2
```
##Setup C/C++ Remote Application
The ability to remotely deploy and debug applications is just as useful as using powerful workstations to cross-compile code. 

1. Go to Run -> Debug Configurations. 
2. Double click on `C/C++ Remote Application` to create a new configuration
3. Under Main, create a new connection with your Gumstix COM's IP address. And fill out Project, C/C++ Application and Remote Absolute File Path for C/C++ Application.

Configure a new connection to the target (COM) in C/C++ Remote Application from Run -> Debug Configurations. Make sure you use TCF as the protocol.

##WIP - 

Installing extra packages into sysroot
-Under development- Install packages using OPKG from an IPK package repository:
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

Get Target Communication Framework Agent (TCF-Agent) on your Gumstix COM
TCF-Agent is a background process that runs as a systemd service and it allows Eclipse to establish a remote debug session. For debug a remote application to work, you will also need network connectivity. Note the IP address. 
```
##Resources
[Yocto Project ADT Introduction Video](http://vimeo.com/30557368)

[1] http://www.yoctoproject.org/docs/1.6/dev-manual/dev-manual.html#adt-eclipse
