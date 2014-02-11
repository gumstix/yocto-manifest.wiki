Welcome to the Gumstix-YoctoProject-Repo wiki!

This page has been created to catch miscellaneous, yet still time-saving, information about the BSP layer. 
For an overview, please visit the [official software development section](http://gumstix.org/software-development/yocto-project.html)

# Images
## Types of Images
There are 3 different images that you can build with the Gumstix BSP Layer. 
* [Gumstix Console Image](https://github.com/gumstix/meta-gumstix-extras/blob/dora/recipes-images/gumstix/gumstix-console-image.bb) - This is console-only image
* [Gumstix XFCE Image](https://github.com/gumstix/meta-gumstix-extras/blob/dora/recipes-images/gumstix/gumstix-xfce-image.bb) - This is a desktop image built on top of the console image
* [Gumstix Test Image](https://github.com/gumstix/meta-gumstix-extras/blob/dora/recipes-images/gumstix/gumstix-test-image.bb) - This image contains tools required to test features such as the Caspa camera
* [Gumstix ROS Image](https://github.com/gumstix/meta-gumstix-extras/blob/dora/recipes-images/gumstix/gumstix-ros-image.bb) - This is a [Robot OS](http://www.ros.org) image

# Kernel 
## Versions
Different COMs and SBCs use different Linux kernels
* [Overo](https://store.gumstix.com/index.php/category/33/) - [omap-3.5] (https://github.com/gumstix/linux/tree/omap-3.5)
* [Duovero](https://store.gumstix.com/index.php/category/43/) - [omap-3.6](https://github.com/gumstix/linux/tree/omap-3.6)
* [Pepper](https://store.gumstix.com/index.php/products/344/) - [am335x-3.2](https://github.com/gumstix/linux/tree/am335x-3.2)

## Kernel Configuration Files
Each Gumstix COMs and SBCs has its own Kernel configuration file
* [Overo](https://github.com/gumstix/meta-gumstix/tree/dylan/recipes-kernel/linux/linux-gumstix-3.5/overo)
* [Duovero](https://github.com/gumstix/meta-gumstix/tree/dylan/recipes-kernel/linux/linux-gumstix-3.6/duovero)
* [Pepper](https://github.com/gumstix/meta-gumstix/tree/dylan/recipes-kernel/linux/linux-gumstix-3.2/pepper)

## U-Boot

### Compile U-Boot
Following steps will let you manually compile U-Boot. 

First you have to set the configuration for your Gumstix board:

For Overo
```
make omap3_overo_config
```

For Duovero
```
make omap4_duovero_config
```

For Pepper

```
make am335x_pepper_config
```

Now we can build

``` 
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- all -j4
```

### U-Boot Commands

To get 4.3 inch touch screen working on Overo:
```
  setenv defaultdisplay lcd43
  setenv nandargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=lcd43:${dvimode} omapdss.def_disp=${defaultdisplay} root=${nandroot} rootfstype=${nandrootfstype}'
  setenv mmcargs 'setenv bootargs console=${console} ${optargs} mpurate=${mpurate} vram=${vram} omapfb.mode=lcd43:${dvimode} omapdss.def_disp=${defaultdisplay} root=${mmcroot} rootfstype=${mmcrootfstype}'
  setenv dvimode 480x272MR-24@60 
```
## Force build/rebuild a package
Bitbake's clean option (eg. `bitbake -c clean virtual/kernel`) does not completely remove the build data. This is especially true for the boot loader and kernel packages. You can do the following to rebuild these packages:

```
bitbake -f -c compile virtual/kernel
bitbake -f -c deploy virtual/kernel
```

## Disable GDM (Login Manager)
Comment out the following line in `conf/local.conf` to disable GDM

```
VIRTUAL-RUNTIME_graphical_init_manager = "gdm"
```

## Useful bitbake commands
```
# Show _image's_ packages
bitbake -g <image> && cat pn-depends.dot | grep -v -e '-native' | grep -v digraph | grep -v -e '-image' | awk '{print $1}' | sort | uniq

# Check if certain _package_ is present on current Yocto Setup
bitbake -s | grep <pkg>

# List all tasks for _package_
bitbake -c listtasks <package>

# Show versions
#bitbake --show-versions | grep <package>
```

Refs: https://community.freescale.com/docs/DOC-94953
