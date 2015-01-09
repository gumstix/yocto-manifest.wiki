## New Kernel
All testing is done on the Kernel 3.17 with Device Tree. There is a separate page for this [here](https://github.com/gumstix/Gumstix-YoctoProject-Repo/wiki/Device-Tree-Kernel). Please also check [the one page project status](https://github.com/gumstix/Gumstix-YoctoProject-Repo/issues/55). It contains useful information on what is and is not working under the new version.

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