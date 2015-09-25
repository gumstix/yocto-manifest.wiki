Running the QT5 Demo application with hardware accelerated graphics using SGX is now quite simple with the latest development version of Gumstix Yocto image.

Note that this SGX+Qt5 integration is only tested on the touch-screen version of Gumstix Pepper SBC.

The [development branch](https://github.com/gumstix/yocto-manifest/tree/dev) of the yocto-manifest has the ingredients for SGX enabled Qt5 image. The major ingredients are Qt5, Linux Kernel 3.18, and TI's Graphics SDK version 5. So be sure to [check out the development branch](https://github.com/gumstix/yocto-manifest/blob/dev/README.md#getting-started) first.

If you already have the development branch checked out, be sure to sync the `local.conf` with the [latest version](https://github.com/gumstix/meta-gumstix-extras/blob/next/conf/local.conf.sample). It sets important SGX related packages.

Now you can create, flash and boot the device:

1. Run `bitbake gumstix-qt5-dev-image` to generate Qt5-SGX Pepper image; and flash to your uSD card.
2. Boot your Pepper SBC. You should see the login prompt on both your serial session and as well as on the LCD screen.
3. From your console screen, login as `root` and run `export QT_QPA_PLATFORM=eglfs && cd /usr/share/qt5everywheredemo-1.0 && ./QtDemo`
4. You should see the touch friendly Qt5 Demo application running on your LCD screen. 