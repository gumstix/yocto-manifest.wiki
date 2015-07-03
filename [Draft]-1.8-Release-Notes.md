##Yocto 1.8 (Fido)
Incremental update. Please look at the [project page](https://www.yoctoproject.org/downloads/core/fido18) for more info.

##New Kernel And Bootloader
U-Boot has been updated to 2015.07 from 2014.10. Linux Kernel has been updated to v3.18 from v3.17.

##WIC utility as the replacement of mk2partsd
The mk2partsd shell script has been replaced by OpenEmbedded's WIC utility.
Please refer to the [Section 6 of README in yocto-manifest](https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card).

##Deploying uEnv.txt
Due to the way WIC tool currently works, un-commenting the `UBOOT_ENV` and `SRC_URI_append` lines in `u-boot.inc` file does not deploy the `uEnv.txt` file to DD-able image. Copying the file manually to the uSD is still necessary.

##Commits
###yocto-manifest
* 66982f0 Update Bootable SD Creation section [1] [2]
* d29ae35 Track Yocto 1.8 (Fido)
* b571471 Add meta-java layer

###meta-gumstix
* 919ce2d Pepper: Load DTB based on the board ID
* 0e56594 Add support for Pepper-DVI
* 63a8325 [U-Boot] Expect ext4 as the rootfs type
* 3c43ef5 conf: set IMAGE_BOOT_FILES for machines
* 4eea4d0 linux-gumstix: Update 3.17-->3.18 (incl. Caspa)
* d2672e9 lttng-modules: Backport fix from 2.6.1
* 61173a6 u-boot: Start tracking 2015.07 development
* 4527ef8 Update layer README for Fido
* 716a278 Correct yocto-manifest link in conf-notes.txt
* 80fb1a9 Revert "Powertop is broken after the c59e3bd26d863723af7ba5e16570b091ef7cdc13"

###meta-gumstix-extras
* 2bad005 Re-include mplayer2 in packagegroup-gumstix
* af830c9 Add a WIC Kickstart (.wks) file
* 5492834 vim: Temporarily workaround hg fetcher error
* 51e529c gdm: Override backlisting
* 6450fe8 polkit-gnome: Backport upgrade from oe/master
* b32b3e8 spidev-test: Grab updated version from linux
* 24aebd3 busybox: Revert 'Include mesg utility'
* 60c4fd6 Revert mpd related patches
* dbed6f2 Update layer README for Fido
* ebf7ccf Revert "php: Remove phar from php package"

[1] https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card