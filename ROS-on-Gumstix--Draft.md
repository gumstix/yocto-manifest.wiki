This article should get users started with ROS (ROS.org) on Gumstix COMs.

* [roscpp-tutorials](http://wiki.ros.org/roscpp_tutorials): Learning ROS with the roscpp_tutorials package is a great start - it attempts to show the features of ROS. 
* [meta-ros](https://github.com/bmwcarit/meta-ros): Cross compiling ROS for ARM devices used to be out of question. To keep x86 compatibility while being relatively mobile, we had to use netbooks despite their weight and size. The meta-ros layer solves this problem by providing ROS specific build framework for ARM devices.
* [Gumstix Yocto Project](https://github.com/gumstix/Gumstix-YoctoProject-Repo)
    The Yocto Project allows the creation of custom linux distributions for embedded systems, including Gumstix-based systems.
* Optionally [Virtual Box image of Ubuntu 12.04 with ROS Hydro](http://www.nootrix.com/2014/04/virtualized-ros-hydro/)
    This virtual machine comes preconfigured with ROS Hydro release. This is will be `master node` which Gumstix COMs running ROS can communicate to.

Gumstix Parlor with Duovero

add these packages to gumstix-console-image.bb

    packagegroup-ros-comm \
    python-wstool \
    python-email \
    python-distutils \
    git \
    git-perltools \
    python-rosinstall \
    rospy-tutorials \
    roscpp-tutorials \

and bitbake

On Virtual Machine
```
$ start roscore
$ rosrun roscpp-tutorials listener
```

On Duovero
```
$ export ROS_ROOT=/usr
$ export ROS_MASTER_URI=http://<Virtual Machine>:11311
$ export CMAKE_PREFIX_PATH=/usr
$ touch /usr/.catkin
$ rosrun roscpp-tutorials talker
```