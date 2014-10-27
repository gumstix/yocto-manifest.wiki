## Network connectivity
### Ifupdown
Ifup does not work well with the kernel 3.17. 

### Network Management
systemd-networkd service [manages network connections](https://github.com/gumstix/meta-gumstix-extras/commit/24f168ea2b4398d306f22eb379a23593030b05d6), including Ethernet and wireless. Ethernet, if cable is attached, will come up and acquire an IP address without any user-side configuration. 

For wireless connectivity, we still need wpa-supplicant to manage roaming and connecting to networks. After specifying wireless network in
`/etc/wpa_supplicant/wpa_supplicant-{mlan0|wlan0}.conf`, simply enable the service like so:
```
$ systemctl enable wpa_supplicant@{mlan0|wlan0}
```