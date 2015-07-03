Yocto Project 1.7 -> 1.8
Kernel v3.17 -> v3.18
U-Boot 2014.10 -> 2015.07

yocto-manifest
* 66982f0 Update Bootable SD Creation section
* d29ae35 Track Yocto 1.8 (Fido)
* b571471 Add meta-java layer

meta-gumstix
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

meta-gumstix-extras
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