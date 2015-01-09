The following table lists the features that are deemed to be essential for this release (Yocto Project 1.7). 

Check mark signifies features that work out of the box 

|                	|                                	| Overo   	| DuoVero 	| Pepper  	|
|----------------	|--------------------------------	|---------	|---------	|---------	|
| Kernel         	|                                	| 3.17     	| 3.17     	| 3.17     	|
| U-Boot         	|                                	| 2014.10 	| 2014.10 	| 2014.10 	|
| SGX            	|                                	|   Not Working    	|    Not Working        	|     Not Working     	|
| WiFi           	| |         	✓ (SD8686 and SD8787)|       ✓   	|        ✓	|
| WiFi on Boot  |`systemctl enable wpa_supplicant@[m|w]lan0` |      	✓|    ✓  	|   ✓    	|
| Bluetooth      	| |    ✓*    	|   [#10](https://github.com/gumstix/Gumstix-YoctoProject-Repo/issues/10)     	|   [#10](https://github.com/gumstix/Gumstix-YoctoProject-Repo/issues/10)       	|
| Ethernet       	|          	|       	 ✓|    ✓ 	|   ✓
| Ethernet on Boot       	|             	|        	✓|   ✓	| ✓	|
| boot / reboot  	|      |✓ |✓ 	|✓ |
| Audio In       	|                                	| ✓	|  |  ✓ (PepperDVI)  	|
| Audio Out      	| `aplayer Front_Center.wav` |  ✓ |  	|    ✓ 	|
| USB OTG  as host    	|   |   Not Working| Not Working   | Working
| USB OTG  as device    	|   |   Not Working | Not Working (system resets)	   | Not Working (system resets)
| USB OTG  hot-plug   	|   |   Not Working | Not Working    | Working (host-only)
| USB Host    	| Powered USB Hub to USB Host                    |    ✓	| ✓  | ✓
| HDMI / DVI     	|                                	| 	✓|   ✓	|  N/A	|
| Resistive Touch Screen     	|                                	|  ✓ with Chestnut43    	| N/A |   ✓*|
| Capacitive Touch Screen     	|                             	| ✓ with Arbor43C  | N/A	| N/A	|
| x-server       	|                                	|✓ | ✓	|   	 ✓|
| Pkg Repo       	|                                	| 	|	| |
| Root Login       	|   user: `root`                             	| ✓	| 	✓| ✓	|
|  User Login       	|   user: `gumstix` pass: `overo`                            	|        ✓	| 	✓|  ✓ 	|
| uSD Creator       	|      	|✓ |✓	| ✓ |
| Camera       	|  	| with 3.5 kernel only |N/A	| N/A |

| XFCE Specific Features               	|                                	| Overo   	| DuoVero 	| Pepper  	|
|----------------	|--------------------------------	|---------	|---------	|---------	|
| Network Manager Wifi on boot |         |    ✓ |  [#55](https://github.com/gumstix/Gumstix-YoctoProject-Repo/issues/55#issuecomment-64830732)  |   ✓
| Network Manager Ethernet on boot |         |   ✓  |  ✓ |   ✓
| Login as root  | |✓ | ✓  |  ✓|
\* Refer the [Gumstix Yocto Project Wiki page](https://github.com/gumstix/Gumstix-YoctoProject-Repo/wiki)
\** Refer to the [Gumstix U-Boot Wiki](https://github.com/gumstix/u-boot/wiki)