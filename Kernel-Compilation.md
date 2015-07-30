There are times when you need to build a kernel using different configuration options. Usually this is straight forward if you are compiling the kernel from the source. However if you are reading this page, it's likely that you are using the Gumstix Yocto Project to build the Linux system for your Gumstix COMs. In other words, the Yocto Project framework is building the kernel for you. And here is one way of changing the kernel configurations and build your customized kernel through the Yocto Project framework:

1. `bitbake virtual/kernel -c menuconfig`
2. //change the configuration, save, and exit - no need to change the file name; just hit enter when it asks for a name.
3. `bitbake virtual/kernel -c compile -f` 
4. `bitbake virtual/kernel -c deploy -f`
5. You should see new uImage (before kernel 3.17) or zImage (kernel 3.17 or later) and a kernel module archive in your deploy directory. 

##Useful Link
[Yocto Project Kernel Development Guide - Generating Configuration File](http://www.yoctoproject.org/docs/1.8/kernel-dev/kernel-dev.html#generating-configuration-files)
