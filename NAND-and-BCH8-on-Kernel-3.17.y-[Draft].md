This is WIP.

First, you need these kernel configs:

```
CONFIG_MTD_NAND_BCH=y
CONFIG_MTD_NAND_ECC_BCH=y
CONFIG_BCH=y
```

Then grab these patches [1], apply them and compile.
With ECC scheme changed to BCH8 on both Kernel and U-Boot, the following commands can be used to flash the boot-loader, kernel, and rootfs to your Overo NAND. Please be aware that NAND flashed previously will not work and *you will lose your data* as it was using a different ECC scheme (HAM1).

At the moment we need to flash MLO (1st stage boot-loader), Kernel and DTS from U-Boot; 
And flash U-Boot (2nd stage boot-loader) and the rootfs (.ubifs) from the Linux user space, due to a bug [2]. 

```
fatload mmc 0 ${loadaddr} MLO
nandecc hw
nand erase 0 20000;
nand erase 20000 20000;
nand erase 40000 20000;
nand erase 60000 20000;
nand write ${loadaddr} 0 20000;
nand write ${loadaddr} 20000 20000;
nand write ${loadaddr} 40000 20000;
nand write ${loadaddr} 60000 20000;

nandecc sw

load mmc 0:2 ${loadaddr} /boot/3.17.7-custom-00009-g2166e98-dirty
nand erase 0x280000 0x800000
nand write ${loadaddr} 0x280000 ${filesize}

load mmc 0:2 ${fdtaddr} /boot/omap3-overo-storm-tobi.dtb
nand write ${fdtaddr} 0x800000 ${filesize}

nand read ${loadaddr} 0x280000 0x500000
nand read ${fdtaddr} 0x800000 0x20000

bootz ${loadaddr} - ${fdtaddr}
```

For U-Boot and root file system:
```

// root file system
ubiformat /dev/mtd4
ubiattach -p /dev/mtd4
ubimkvol /dev/ubi0 -N rootfs -s 480MiB
ubiupdatevol /dev/ubi0_0 /path/to/ubifs.img
mount -t ubifs ubi0:rootfs /media

// U-Boot
flash_erase /dev/mtd1 0 0
nandwrite -s 0 /dev/mtd1 /boot/u-boot.img -p
```

[1] https://gist.github.com/adam-lee/84ad4ebe5db4d4788d89

[2] http://permalink.gmane.org/gmane.comp.boot-loaders.u-boot/209579