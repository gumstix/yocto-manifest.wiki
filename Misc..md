# Template for New Yocto Release Check-list

The following table lists the features that are deemed to be essential for this release (Yocto Project 1.7). Feel free to comment.

Check mark signifies features that work out of the box 

|                	|                                	| Overo   	| DuoVero 	| Pepper  	|
|----------------	|--------------------------------	|---------	|---------	|---------	|
| Kernel         	|                                	| 3.5     	| 3.6     	| 3.2     	|
| U-Boot         	|                                	| 2014.01 	| 2014.01 	| 2012.10 	|
| SGX            	|                                	|         	|         	|         	|
| WiFi           	| |         	|          	|        	|
| WiFi on Boot  | |      	|      	|       	|
| Bluetooth      	| |        	|       	|          	|
| Ethernet       	|          	|        	|    	|   
| Ethernet on Boot       	|             	|        	|   	| 	|
| boot / reboot  	|      | | 	| |
| Audio In       	|                                	| 	|  |    	|
| Audio Out      	| |  |  	|     	|
| USB OTG  as host    	|   |    	|    | 
| USB Host    	| Powered USB Hub to USB Host                    |    	|   | 
| HDMI / DVI     	|                                	| 	|   	|  	|
| Resistive Touch Screen     	|                                	|      	|   	|   |
| Capacitive Touch Screen     	|                                	|| 	|	|
| x-server       	|                                	| | 	|   	|
| Pkg Repo       	|                                	| 	|	| |
| Root Login       	|   user: `root`                             	| 	| 	| 	|
| User Login       	|   user: `gumstix` pass: `overo`                            	|        	| 	|   	|
| uSD Creator       	|      	| |	|  |

| XFCE Specific Features               	|                                	| Overo   	| DuoVero 	| Pepper  	|
|----------------	|--------------------------------	|---------	|---------	|---------	|
| Network Manager Wifi on boot |         |     |    |  
| Network Manager Ethernet on boot |         |     |   |  
| Login as root  | | |  | |
\* Refer the [Gumstix Yocto Project Wiki page](https://github.com/gumstix/Gumstix-YoctoProject-Repo/wiki)
\** Refer to the [Gumstix U-Boot Wiki](https://github.com/gumstix/u-boot/wiki)