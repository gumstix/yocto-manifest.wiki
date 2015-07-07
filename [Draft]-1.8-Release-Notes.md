##Yocto 1.8 (Fido)
Incremental update. Please look at the [project page](https://www.yoctoproject.org/downloads/core/fido18) for more info.

##New Kernel And Bootloader
U-Boot has been updated to `2015.07` from `2014.10`. Linux Kernel has been updated to `v3.18` from `v3.17`.

##Root filesystem is now ext4
The new uSD flash tool `wic` will format the root filesystem with ext4 for Gumstix images. U-Boot has been updated to work with this change - [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7).

##WIC utility as the replacement of mk2partsd
The mk2partsd shell script has been replaced by OpenEmbedded's WIC utility.
Please refer to the [Section 6 of README in yocto-manifest](https://github.com/gumstix/yocto-manifest). Additionally a [guide of how to resize the root partition](https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card) could be helpful.

##Deploying uEnv.txt
Due to the way WIC tool currently works, un-commenting the `UBOOT_ENV` and `SRC_URI_append` lines in `u-boot.inc` file does not deploy the `uEnv.txt` file to DD-able image. Copying the file manually to the uSD is still necessary.

###Notable Platform Updates
Overo
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - Caspa Camera module is now supported by the Device Tree kernel
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - NAND PoP is support is added to Overo Kernel DTS and U-Boot. Both Linux Kernel and U-Boot use BCH8
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - WiLink8 support added
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - TobiDuo and Arbor43C expansion boards have DTS 
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5) - Expect EXT4 root filesystem

Pepper
* [0e565](https://github.com/gumstix/meta-gumstix/commit/0e56594fe7425645a7d150b8d46783eaba912a26) - Pepper-DVI (`am335x-pepper-dvi.dts`) is supported
* [5e904](http://git.denx.de/?p=u-boot.git;a=commit;h=5e90470a866875984820dbc48c9b881e0ce773ba) - Memory type detection algorithm (DDR2/DDR3) in U-Boot has been merged
* [919ce](https://github.com/gumstix/meta-gumstix/commit/919ce2df0ba0dc151520f4858bae0a9529e8627a) - DTB selection logic (Pepper/Pepper-DVI) in U-Boot is available and to be upstreamed
* [4eear](https://github.com/gumstix/meta-gumstix/commit/4eea4d0dc6af83c320b613f4c969bae9997af8d7) - Fix frequency scaling on Gumstix Pepper
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7) Expect EXT4 root filesystem

DuoVero
* [63a83](https://github.com/gumstix/meta-gumstix/commit/63a8325d76496fb6b0a939310d81a968e1edd3d5#diff-a7f8638353dc91533a6f2a27fb18f9f7) Expect ext4 root filesystem

##Commits
###yocto-manifest
* [66982f0](https://github.com/gumstix/yocto-manifest/commit/66982f0) Update Bootable SD Creation section [1] [2]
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
* [2bad005](https://github.com/gumstix/meta-gumstix/commit/2bad005) Re-include mplayer2 in packagegroup-gumstix
* [af830c9](https://github.com/gumstix/meta-gumstix/commit/af830c9) Add a WIC Kickstart (.wks) file
* [5492834](https://github.com/gumstix/meta-gumstix/commit/5492834) vim: Temporarily workaround hg fetcher error
* [51e529c](https://github.com/gumstix/meta-gumstix/commit/51e529c) gdm: Override backlisting
* [6450fe8](https://github.com/gumstix/meta-gumstix/commit/6450fe8) polkit-gnome: Backport upgrade from oe/master
* [b32b3e8](https://github.com/gumstix/meta-gumstix/commit/b32b3e8) spidev-test: Grab updated version from linux
* [24aebd3](https://github.com/gumstix/meta-gumstix/commit/24aebd3) busybox: Revert 'Include mesg utility'
* [60c4fd6](https://github.com/gumstix/meta-gumstix/commit/60c4fd6) Revert mpd related patches
* [dbed6f2](https://github.com/gumstix/meta-gumstix/commit/dbed6f2) Update layer README for Fido
* [ebf7ccf](https://github.com/gumstix/meta-gumstix/commit/ebf7ccf) Revert "php: Remove phar from php package"

## Current Draw
Following is the summary of current draw tested. Each data cell represents `mean[A] (min[A] - max[A])`.

|                              |     Overo w/ [Tobi](https://store.gumstix.com/expansion/overo-expansion/tobi.html)    |   DuoVero w/ [Parlor](https://store.gumstix.com/parlor.html)  |         Pepper        |
|------------------------------|:--------------------:|:--------------------:|:---------------------:|
|   **Image Type**             |        console       |        console       |        console        |
|   **With WiFi**        |  **[FireStorm-Y](https://store.gumstix.com/coms/overo-coms/overo-firestorm-y-com.html)**        |  **[Zypher](https://store.gumstix.com/duovero-zephyr-com.html)**            |  **[Pepper](https://store.gumstix.com/computers/pepper.html)**             |
|   During Boot           |  0.284 (0.217 ~ 0.394) |  0.419 (0.234 ~ 0.845) |  0.248 (0.190 ~ 0.359)  |
|   At Idle               |  0.167 (0.165 ~ 0.171) |  0.186 (0.167 ~ 0.262) | 0.22155 (0.220 ~ 0.225) |
|   At Idle (Eth0 On)     |  0.245 (0.242 ~ 0.251) |  0.287 (0.267 ~ 0.435) |  0.216 (0.214 ~ 0.219)  |
|   At Idle (Wifi On / Eth0 Off) |  0.183 (0.175 ~ 0.238) | 0.2202 (0.180 ~ 0.387) |  0.233 (0.220 ~ 0.364)  |
|   At Idle (Wifi On / Eth0 On)  |                      |  0.395 (0.263 ~ 0.581) |  0.244 (0.215 ~ 0.419)  |
|   At 100% CPU Load      |  0.368 (0.361 ~ 0.377) |  0.790 (0.741 ~ 0.987) |   0.268 (0.55 ~ 0.290)  |
|   During WiFi Receive   |   0.38 (0.322 ~ 0.415) |  0.481 (0.317 ~ 0.640) |  0.338 (0.317 ~ 0.375)  |
|   During Eth0 Receive   |  0.371 (0.324 ~ 0.404) |  0.505 (0.402 ~ 0.723) |  0.340 (0.321 ~ 0.368)  |
|   **Without WiFi**      |    **[SandStorm](https://store.gumstix.com/coms/overo-coms/overo-sandstorm-com.html)**       |   **[Crystal](https://store.gumstix.com/duovero-crystal-com.html)**          |                       |
|   During Boot           |  0.275 (0.222 ~0.327)  |  0.325 (0.162 ~ 0.611) |                       |
|   At Idle (No Eth0)     |   0.21 (0.20 ~ 0.21)   |  0.169 (0.156 ~ 0.325) |                       |
|   At Idle (Eth0 On)     |  0.25 (0.247 ~ 0.287)  |  0.246 (0.205 ~ 0.409) |                       |
|   At 100% CPU Load      | 0.3215 (0.314 ~ 0.325) |  0.758 (0.723 ~ 0.802) |                       |
|   During Eth0 Receive   |  0.357 (0.321 ~ 0.387) |  0.503 (0.267 ~ 0.717) |                       |

* **During Boot**: Current draw during the boot process. Only power and USB-serial console are attached
* **At Idle**: Current draw after boot process is completed. 
* **At Idle (Eth0 On)**: Ethernet cable attached, and IP acquired. WiFi not connected, and inactive.
* **At Idle (Wifi On / Eth0 Off)**: WiFi connected, and IP acquired. Eth0 unplugged.
* **At Idle (Wifi On / Eth0 On)**: Both WiFi and Eth0 have acquired IP addresses.
* **At 100% CPU Load**: `$ stress --cpu 1|2 --io 4 --vm 2 --vm-bytes 128M --timeout 30s`
* **During WiFi Receive**: `$ wget --bind-address=[WLAN0 IP]` from a local network file storage
* **During Eth0 Receive**: `$ wget --bind-address=[Eth0 IP]` from a local network file storage

[1] https://github.com/gumstix/yocto-manifest/wiki/Resizing-Bootable-uSD-card