This article should get users started with ROS (ROS.org) on Gumstix COMs. The objective of this article is to introduce the ROS installation method on the Gumstix using the Yocto Project framework to users who are already familiar with ROS in desktop environment.

## Why read on?
Unlike x86 systems, running ROS on embedded devices like the Gumstix used to be a challenge. Different solutions and methods became available over time, but they were difficult to setup and/or maintain. This article presents a method that is maintainable, reproducible and standardized.

## Ingredients:
* [Gumstix Yocto Project](https://github.com/gumstix/yocto-manifest)
The Yocto Project allows the creation of custom Linux distributions for embedded systems, including Gumstix-based systems. 
* [meta-ros](https://github.com/bmwcarit/meta-ros): Cross compiling ROS for ARM devices used to be out of question. The meta-ros layer, as a part of the Yocto Project framework, solves this problem by providing the ROS specific build framework for ARM devices.
* [roscpp-tutorials](http://wiki.ros.org/roscpp_tutorials): Learning ROS with the roscpp_tutorials package is a great start - it attempts to show the features of ROS. 
* Gumstix COM (Overo, Duovero, Pepper): Your choice!
* (Optional) Master ROS node: This could be your workstation or a 2nd Gumstix COM. ROS is a distributed system and usually robots are the clients. Note that this is optional. You can run both master and client nodes on a single Gumstix COM.

##Getting ROS on your COM
There are two approaches. The Easy Way will set you up with the basic ROS environment with little effort. It will use the Gumstix Package repository to install ROS. Note that not all ROS packages are available from Gumstix package repository. So it is recommended that you also try the Expert Way in the following section to build your own image from scratch.

### Easy Way
1. Get the latest image from [Gumstix Getting Started](http://gumstix.org/getting-started-guide.html). Either XFCE or the console image will work. 

1. Boot your COM, and update meta data of the package repository
    ```
    $ smart update
    ```

1. Install ROS packages from the package repository
    ```
    smart install \
        packagegroup-ros-comm \ 
        python-wstool \
        python-email \
        python-distutils \
        git \
        git-perltools \
        python-rosinstall \
        rospy-tutorials \
        roscpp-tutorials \
        screen \
    ```

### Expert Way
After setting up the Gumstix Yocto Project repo, add these packages to gumstix-console-image.bb

    packagegroup-ros-comm \
    python-wstool \
    python-email \
    python-distutils \
    git \
    git-perltools \
    python-rosinstall \
    rospy-tutorials \
    roscpp-tutorials \
    screen \

and bitbake. Note that this works only on Ubuntu 12.04, 14.04, 14.10, and 15.04 until [this bug](https://github.com/bmwcarit/meta-ros/issues/291) is resolved.

##The Fun Part
At this point you can boot the COM. Make sure these environment variables are set before you go further:

    export ROS_ROOT=/opt/ros/hydro
    export PATH=$PATH:/opt/ros/hydro/bin
    export LD_LIBRARY_PATH=/opt/ros/hydro/lib
    export PYTHONPATH=/opt/ros/hydro/lib/python2.7/site-packages
    export ROS_MASTER_URI=http://<<Virtual Machine>>:11311
    export CMAKE_PREFIX_PATH=/opt/ros/hydro
    touch /opt/ros/hydro/.catkin

On the master node (this could be your workstation or a Gumstix), run `roscore` and the `listener` program:
```
    $ roscore
```

On another terminal:
  
```
    $ rosrun roscpp_tutorials listener
```

`roscore` is required for ROS nodes to communicate with one another. The `listener` app is a demo application which listens to `talker`.

On your COM, make sure to configure the ROS environment variables again as above, and then start the talker node!

```
    $ rosrun roscpp_tutorials talker
```

If all worked out well, you should see the following:

On your Gumstix COM
```
root@duovero:~$  rosrun roscpp_tutorials talker
[ INFO] [946685885.327387333]: hello world 0
[ INFO] [946685885.427301895]: hello world 1
[ INFO] [946685885.526972312]: hello world 2
[ INFO] [946685885.626978428]: hello world 3
[ INFO] [946685885.726984541]: hello world 4
[ INFO] [946685885.826960135]: hello world 5
[ INFO] [946685885.926935729]: hello world 6
[ INFO] [946685886.027002874]: hello world 7
[ INFO] [946685886.127192093]: hello world 8
[ INFO] [946685886.226923546]: hello world 9
[ INFO] [946685886.326929657]: hello world 10
[ INFO] [946685886.427179908]: hello world 11
[ INFO] [946685886.527216538]: hello world 12
[ INFO] [946685886.627192135]: hello world 13
[ INFO] [946685886.727167728]: hello world 14
[ INFO] [946685886.827173840]: hello world 15
[ INFO] [946685886.927179951]: hello world 16
[ INFO] [946685887.027186062]: hello world 17
[ INFO] [946685887.127192174]: hello world 18
```

On your ROS master's terminal window:
```
root@duovero:~$ rosrun roscpp_tutorials listener
[ INFO] [1398449577.583563416]: I heard: [hello world 3]
[ INFO] [1398449577.683447030]: I heard: [hello world 4]
[ INFO] [1398449577.783366976]: I heard: [hello world 5]
[ INFO] [1398449577.883641536]: I heard: [hello world 6]
[ INFO] [1398449577.985739907]: I heard: [hello world 7]
[ INFO] [1398449578.084314888]: I heard: [hello world 8]
[ INFO] [1398449578.183480497]: I heard: [hello world 9]
[ INFO] [1398449578.284073752]: I heard: [hello world 10]
[ INFO] [1398449578.383731430]: I heard: [hello world 11]
[ INFO] [1398449578.484017273]: I heard: [hello world 12]
[ INFO] [1398449578.584418804]: I heard: [hello world 13]
[ INFO] [1398449578.683831420]: I heard: [hello world 14]
[ INFO] [1398449578.784019012]: I heard: [hello world 15]
[ INFO] [1398449578.884434399]: I heard: [hello world 16]
[ INFO] [1398449578.986788764]: I heard: [hello world 17]
[ INFO] [1398449579.084779013]: I heard: [hello world 18]
```

Here the `talker` app is sending messages to the `listener` app! In other words, the client node and the master node are communicating using the ROS framework.

##Where to go from here?

Guys at the BMW Car IT group have put tremendous effort into making ROS more readily available for ARM devices in the past year. You can add the ROS packages you need to the `gumstix-console-image.bb` like you did in the Build ROS section. I recommend exploring the [meta-ros](https://github.com/bmwcarit/meta-ros) tree to see what's available. However, while they are working hard to make more ROS packages available everyday, you may not find all the necessary packages ready to go in [meta-ros](https://github.com/bmwcarit/meta-ros). In such case, you can help out the project by creating a recipe for the package, or ask _nicely_ in https://github.com/bmwcarit/meta-ros/issues?state=open

##Getting help
- For meta-ros specific questions - [meta-ros](https://github.com/bmwcarit/meta-ros/issues)
- For meta-gumstix (Gumstix Yocto Project) - [Gumstix Yocto Project](https://github.com/gumstix/Gumstix-YoctoProject-Repo)