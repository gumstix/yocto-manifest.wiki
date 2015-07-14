##Yocto 1.8 (Fido)
Please look at the [project page](https://www.yoctoproject.org/downloads/core/fido18) for more info.

##New Kernel And Bootloader
U-Boot has been updated to `2015.07` from `2014.10`. Linux Kernel has been updated to `v3.18` from `v3.17`.

##Root filesystem is now ext4
The new uSD flash tool `wic` will format the root filesystem with ext4 for Gumstix images. U-Boot has been updated to work with this change - [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7).

##WIC utility as the replacement of mk2partsd
The mk2partsd shell script has been replaced by OpenEmbedded's WIC utility.
Please refer to the [Section 6 of README in yocto-manifest](https://github.com/gumstix/yocto-manifest). Additionally a [guide of how to resize the root partition](https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card) could be helpful.
Note that the root filesystem partition label is now changed to `root`, from `rootfs`.

##Deploying uEnv.txt
Due to the way WIC tool currently works, un-commenting the `UBOOT_ENV` and `SRC_URI_append` lines in `u-boot.inc` file does not deploy the `uEnv.txt` file to DD-able image. Copying the file manually to the uSD is still necessary.

###Notable Platform Updates

* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - Caspa Camera module is now supported by the Device Tree kernel
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - NAND PoP is support is added to Overo Kernel DTS and U-Boot. Both Linux Kernel and U-Boot use BCH8
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - WiLink8 support added
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - TobiDuo and Arbor43C expansion boards have DTS 
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5) - Expect EXT4 root filesystem
* [0e565](https://github.com/gumstix/meta-gumstix/commit/0e56594fe7425645a7d150b8d46783eaba912a26) - Pepper-DVI (`am335x-pepper-dvi.dts`) is supported
* [5e904](http://git.denx.de/?p=u-boot.git;a=commit;h=5e90470a866875984820dbc48c9b881e0ce773ba) - Memory type detection algorithm (DDR2/DDR3) in U-Boot has been merged
* [919ce](https://github.com/gumstix/meta-gumstix/commit/919ce2df0ba0dc151520f4858bae0a9529e8627a) - DTB selection logic (Pepper/Pepper-DVI) in U-Boot is available and to be upstreamed
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - Fix frequency scaling on Gumstix Pepper
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7) Expect EXT4 root filesystem
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7) Expect ext4 root filesystem

##Commits
###yocto-manifest
* [66982f0](https://github.com/gumstix/yocto-manifest/commit/66982f0) [Update Bootable SD Creation section](https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card)
* [d29ae35](https://github.com/gumstix/yocto-manifest/commit/d29ae35) Track Yocto 1.8 (Fido)
* [b571471](https://github.com/gumstix/yocto-manifest/commit/b571471) Add meta-java layer

###meta-gumstix
* [919ce2d](https://github.com/gumstix/meta-gumstix/commit/919ce2d) Pepper: Load DTB based on the board ID
* [0e56594](https://github.com/gumstix/meta-gumstix/commit/0e56594) Add support for Pepper-DVI
* [63a8325](https://github.com/gumstix/meta-gumstix/commit/63a8325) [U-Boot] Expect ext4 as the rootfs type
* [3c43ef5](https://github.com/gumstix/meta-gumstix/commit/3c43ef5) conf: set IMAGE_BOOT_FILES for machines
* [4eea4d0](https://github.com/gumstix/meta-gumstix/commit/4eea4d0) linux-gumstix: Update 3.17-->3.18 (incl. Caspa)
* [d2672e9](https://github.com/gumstix/meta-gumstix/commit/d267e9) lttng-modules: Backport fix from 2.6.1
* [61173a6](https://github.com/gumstix/meta-gumstix/commit/61173a6) u-boot: Start tracking 2015.07 development
* [4527ef8](https://github.com/gumstix/meta-gumstix/commit/4527ef8) Update layer README for Fido
* [716a278](https://github.com/gumstix/meta-gumstix/commit/716a278) Correct yocto-manifest link in conf-notes.txt
* [80fb1a9](https://github.com/gumstix/meta-gumstix/commit/80fb1a9) Revert "Powertop is broken after the c59e3bd26d863723af7ba5e16570b091ef7cdc13"

###meta-gumstix-extras
* [2bad005](https://github.com/gumstix/meta-gumstix-extras/commit/2bad005) Re-include mplayer2 in packagegroup-gumstix
* [af830c9](https://github.com/gumstix/meta-gumstix-extras/commit/af830c9) Add a WIC Kickstart (.wks) file
* [5492834](https://github.com/gumstix/meta-gumstix-extras/commit/5492834) vim: Temporarily workaround hg fetcher error
* [51e529c](https://github.com/gumstix/meta-gumstix-extras/commit/51e529c) gdm: Override backlisting
* [6450fe8](https://github.com/gumstix/meta-gumstix-extras/commit/6450fe8) polkit-gnome: Backport upgrade from oe/master
* [b32b3e8](https://github.com/gumstix/meta-gumstix-extras/commit/b32b3e8) spidev-test: Grab updated version from linux
* [24aebd3](https://github.com/gumstix/meta-gumstix-extras/commit/24aebd3) busybox: Revert 'Include mesg utility'
* [60c4fd6](https://github.com/gumstix/meta-gumstix-extras/commit/60c4fd6) Revert mpd related patches
* [dbed6f2](https://github.com/gumstix/meta-gumstix-extras/commit/dbed6f2) Update layer README for Fido
* [ebf7ccf](https://github.com/gumstix/meta-gumstix-extras/commit/ebf7ccf) Revert "php: Remove phar from php package"
* [00bb95c](https://github.com/gumstix/meta-gumstix-extras/commit/00bb95c) robovero: fix up path for installed library

## Power Draw
Following is the summary of current draw tested.

|                              |     Overo w/ [Tobi](https://store.gumstix.com/expansion/overo-expansion/tobi.html)    |   DuoVero w/ [Parlor](https://store.gumstix.com/parlor.html)  |         Pepper        |
|------------------------------|:--------------------:|:--------------------:|:---------------------:|
|   **Image Type**             |        console       |        console       |        console        |
|   **With WiFi**        |  **[FireStorm-Y](https://store.gumstix.com/coms/overo-coms/overo-firestorm-y-com.html)**        |  **[Zephyr](https://store.gumstix.com/duovero-zephyr-com.html)**            |  **[Pepper](https://store.gumstix.com/computers/pepper.html)**             |
| In U-Boot               | 1.45W                  |    1.34W                    |     0.95W                    |   
|   During Boot           |  1.42W (max. 1.97W) |  2.1W (max. 4.2W) |  1.24W (max. 1.8W)  |
|   At Idle (Wifi On / Eth0 On)  | 1.28W (max. 1.46W) |  1.98W (max. 2.9W) | 1.22W  (max. 2.1W)  |
|   At 100% CPU Load      |  1.84W (max. 1.9W ) |  3.95W (max. 4.9W) |  1.34W (max. 1.45W )  |

* **During Boot**: Current draw during the boot process. Only power and USB-serial console are attached
* **At Idle**: Current draw after boot process is completed. 
* **At Idle (Wifi On / Eth0 On)**: Both WiFi and Eth0 have acquired IP addresses.
* **At 100% CPU Load**: `$ stress --cpu 1|2 --io 4 --vm 2 --vm-bytes 128M --timeout 30s`