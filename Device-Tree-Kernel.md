## How to compile device tree blob(dtb) for duovero in the 3.17 kernel
If the cross-compiler is installed in the kernel source directory, type the following:
```
make  ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap4-duovero-parlor.dtb
```
Copy the `omap4-duovero-parlor.dtb` and `zImage` to `/media/username/rootfs/boot` directory (not the /boot partition). 
Reset the board and go.

[Reference](http://stackoverflow.com/questions/24660783/unable-to-compile-linux-dtb)


## How to boot 3.17 kernel on Duovero.
### Get DT compatible U-Boot
Download the u-boot source from latest git repo:

```
git clone git://git.denx.de/u-boot.git
```

Prepare configuration for DuoVero:

```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- duovero_config
```
Make sure you have installed ARM cross compilers and compile the u-boot for DuoVero:
```
make CROSS_COMPILE=arm-linux-gnueabi-
```
Replace the u-boot image in the boot partition.

###Download and compile DT kernel
The 3.17 kernel supports DT(device tree). We can compile the omap4-duovero-parlor.dtb and put it in the rootfs/boot/ directory. Build the kernel zImage and put it in the rootfs/boot directory as well.

To get the kernel:
```
git init
git remote add linus https://github.com/user/repo.git git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux-2.6.git
git checkout v3.17
```
Config the kernel and build 
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap2plus_defconfig
```
If you are using the latest root file system built from Gumstix Yocto Project 1.6 or later, make sure you enable these two configurations in the kernel configuration file as the systemd needs them:

```
CONFIG_CGROUPS
CONFIG_FHANDLE
```

Then you can build the kernel like this:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- uImage LOADADDR=82000000
```
The kernel should boot all the way to the console.

To install current kernel modules to SD card root file system, use
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- modules -j 4
sudo INSTALL_MOD_PATH=/media/username/rootfs make ARCH=arm
CROSS_COMPILE=arm-linux-gnueabi- modules_install
```

## U-Boot 2014.10 and Gumstix Chestnut43
Unlike Gumstix Pepper SBC which does not need any special U-Boot configuration, Gumstix Overo looks for certain U-Boot parameters to set up a display, because the Overo COM family has more complexity due to different expansion boards have different types of display output. DVI works out of the box with U-Boot 2014.10 and the Kernel 3.17. The 4.3 inch resistive touch screen needs changes in a U-Boot parameter. This U-Boot argument has to be modified in accordance to the naming convention of the Overo's device-tree structure. 

Set the `defaultdisplay` variable to `display0`. `display0` is the name used in the device tree structure of Gumstix Overo.

```
setenv defaultdisplay=display0
saveenv 
```