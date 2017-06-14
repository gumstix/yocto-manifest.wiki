Enabling SGX (hardware accelerated graphics) on Gumstix Overo COMs is possible with [Gumstix Yocto Project](https://github.com/gumstix/yocto-manifest/tree/dev). Note that the procedure is simliar to [Gumstix Pepper SBC's](https://github.com/gumstix/yocto-manifest/wiki/Running-QT5-with-SGX-on-Gumstix-Pepper), with an additional Kernel configuration. Gumstix Overo needs to run [the Linux Kernel V3.5.7](https://github.com/gumstix/meta-gumstix/tree/fido/recipes-kernel/linux/linux-gumstix-3.5), not the latest V3.18, to run SGX.

The custom, SGX enabled, image builds on the development branch of the [Gumstix Yocto Project](https://github.com/gumstix/yocto-manifest/tree/dev). A couple things need to be modified to add TI's Graphics SDK (v5) and Qt5-SGX demo applications. So be sure to [set up the Yocto Project build environment](https://github.com/gumstix/yocto-manifest/blob/dev/README.md#getting-started) first. Note that you need the _development_ branch. The master branch has not been updated with necessary [kernel patch](https://github.com/gumstix/meta-gumstix/blob/next/recipes-kernel/linux/linux-gumstix-3.5/0036-Add-missing-SGX-header.patch).

Now you can make necessary changes to add SGX, build an image, and boot your device:

1. Uncomment these lines from [`local.conf`](https://github.com/gumstix/meta-gumstix-extras/blob/next/conf/local.conf.sample) located in `build/conf/`:
   ```
   # Specify SGX GFX providers for Overo
   PREFERRED_PROVIDER_virtual/egl_overo ?= "libgles-omap3"
   PREFERRED_PROVIDER_virtual/libgles1_overo ?= "libgles-omap3"
   PREFERRED_PROVIDER_virtual/libgles2_overo ?= "libgles-omap3"
   
   PREFERRED_VERSION_libgles-omap3_overo = "5.01.01.02"
   PREFERRED_VERSION_omap3-sgx-modules_overo = "5.01.01.02"
    
   PREFERRED_PROVIDER_virtual/kernel = "linux-gumstix"
   PREFERRED_VERSION_linux-gumstix = "3.5.7"
   ```

2. Uncomment these packages from [`gumstix-qt5-dev-image.bb`](https://github.com/gumstix/meta-gumstix-extras/blob/next/recipes-images/gumstix/gumstix-qt5-dev-image.bb) in `poky/meta-gumstix-extras/recipes-images/gumstix/`:
   ```
   IMAGE_INSTALL_append_overo = " \
     qt5-demo-extrafiles \
     qt5everywheredemo \
     libdrm \
   "
   ```
3. Uncomment this line from [`qtbase_git.bbappend`](https://github.com/gumstix/meta-gumstix-extras/blob/next/recipes-qt5/qtbase/qtbase_git.bbappend) in `poky/meta-gumstix-extras/recipes-qt5/qtbase/qtbase_git.bbappend`:

   ```
   PACKAGECONFIG_GL_overo = "gles2 linuxfb"
   ```
   
4. Run `bitbake gumstix-qt5-dev-image` to generate Qt5-SGX Overo image; and flash to your uSD card.
5. Boot your Overo COM. You should see the login prompt on both your serial session and as well as on the external HDMI screen.
6. From your console screen, login as `root` and run Qt5-SGX demo:

   ```
   export QT_QPA_PLATFORM=eglfs && cd /usr/share/qt5everywheredemo-1.0 && ./QtDemo
   ```

7. You should see the touch friendly Qt5 Demo application running on your external display. 