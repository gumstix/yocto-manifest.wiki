This article should get users started with ROS (ROS.org) on Gumstix COMs.

-roscpp-tutorials: http://wiki.ros.org/roscpp_tutorials
-meta-ros: https://github.com/bmwcarit/meta-ros
-Gumstix Yocto Project: https://github.com/gumstix/Gumstix-YoctoProject-Repo
-Virtual Box image of Ubuntu 12.04 with ROS Hydro: nootrix.com/2014/04/virtualized-ros-hydro/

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