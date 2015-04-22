## How to compile device tree blob(dtb) for duovero in the 3.17 kernel
If the cross-compiler is installed in the kernel source directory, type the following:
```
make  ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap4-duovero-parlor.dtb
```
Or simply,
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- dtbs
```
will build all the relavent device tree blobs.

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

While working with older u-boot versions (< 2013) you would need a uImage, while more recent u-boot versions support booting with a zImage.
So depending on that, you would then build your kernel as follows:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- uImage LOADADDR=82000000
```
or
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- zImage
```
Copy the `omap4-duovero-parlor.dtb` and `zImage` to `/media/username/rootfs/boot` directory (not the /boot partition). 
Reset the board and go.

The kernel should boot all the way to the console.

To install current kernel modules to SD card root file system, use
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- modules -j 4
sudo INSTALL_MOD_PATH=/media/username/rootfs make ARCH=arm
CROSS_COMPILE=arm-linux-gnueabi- modules_install
```