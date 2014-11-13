## New Kernel
All testing is done on the Kernel 3.17 with Device Tree.

###
If Overo's expansion board does not have correctly board ID in its EEPROM, booting will fail as below: 
```
U-Boot 2014.10 (Nov 13 2014 - 09:27:04)

OMAP36XX/37XX-GP ES1.2, CPU-OPP2, L3-200MHz, Max CPU Clock 1 Ghz
Gumstix Overo board + LPDDR/NAND
I2C:   ready
DRAM:  512 MiB
NAND:  1024 MiB
MMC:   OMAP SD/MMC: 0
Board revision: 1
Direct connection on mmc2
Unrecognized expansion board 0x02020202
Die ID #5d1e00229ff80000015475c20a023025
Net:   smc911x-0
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
reading boot.scr
** Unable to read file boot.scr **
reading uEnv.txt
** Unable to read file uEnv.txt **
reading uImage
** Unable to read file uImage **
4725456 bytes read in 316 ms (14.3 MiB/s)
** File not found /boot/omap3-overo-storm-.dtb **
Booting from nand ...

NAND read: device 0 offset 0x280000, size 0x800000
Error: Bad compare! failed
Error: Bad compare! failed
Error: Bad compare! failed
``` 

The bootloader assembles a file name based on the version of the COM and the name of the board, and uses the name to load a device tree blob. This process has failed in the above because it cannot read the board name. 

Simply setting the board name from the U-Boot prompt fixes the issue. For example, for Tobi board:

```
setenv expansionname tobi
saveenv
reset
```

Device Tree supported board names include summit, tobi, palo43, chestnut43, gallop43, and alto35. 

You can check what other names are available from the repository:

```
adam@frank:~/Code/u-boot$ git grep expansionname
board/overo/overo.c:270:                setenv("expansionname", "summit");
board/overo/overo.c:277:                setenv("expansionname", "tobi");
board/overo/overo.c:298:                setenv("expansionname", "palo43");
board/overo/overo.c:305:                setenv("expansionname", "chestnut43");
board/overo/overo.c:317:                setenv("expansionname", "gallop43");
board/overo/overo.c:325:                setenv("expansionname", "alto35");
board/overo/overo.c:358:                setenv("expansionname", "tobi");
board/overo/overo.c:362:                        setenv("expansionname", "tobi");
include/configs/omap3_overo.h:155:                              "setenv fdtfile omap3-${boardname}-${expansionname}.dtb;" \
```

## Network connectivity
### Ifupdown
`ifup` script does not work well with the kernel 3.17. It fails to acquire an IP through `udhcpc`. 

The following works well however:
```
ifconfig mlan0 up
wpa_supplicant -i mlan0 -c /etc/wpa_supplicant.conf&
udhcpc -R -b -p /var/run/udhcpc.mlan0.pid -i mlan0
```

### Network Management
`systemd-networkd` service [manages network connections](https://github.com/gumstix/meta-gumstix-extras/commit/24f168ea2b4398d306f22eb379a23593030b05d6), including Ethernet and wireless. Ethernet, if cable is attached, will come up and acquire an IP address without any user-side configuration. 

For wireless connectivity, we still need `wpa-supplicant` to manage roaming and connecting to networks. After specifying wireless network in
`/etc/wpa_supplicant/wpa_supplicant-{mlan0|wlan0}.conf`, simply enable the service like so:
```
$ systemctl enable wpa_supplicant@{mlan0|wlan0}
```