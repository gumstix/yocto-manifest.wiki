## How to compile device tree blob(dtb) for duovero in the 3.17 kernel
If the cross-compiler is installed in the kernel source directory, type
```
make  ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- omap4-duovero-parlor.dtb
```
Copy the omap4-duovero-parlor.dtb and zImage to /media/yourname/rootfs/boot folder (not the /boot partition)
Reset the board and go.

[Reference](http://stackoverflow.com/questions/24660783/unable-to-compile-linux-dtb)


## How to boot 3.17.rc7 kernel on Gumstix Duovero
Download and cross-compile latest u-boot.
```
git clone git://git.denx.de/u-boot.git
```

Make sure you have installed ARM cross compilers and compile the u-boot for Gumstix Duovero:
```
make CROSS_COMPILE=arm-none-linux-gnueabi-
```
Replace the U-boot image in the boot partition.