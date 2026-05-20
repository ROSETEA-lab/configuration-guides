# Intel RealSense 📷

> ⚠️ This guide was tested on Ubuntu 24.04 with ROS 2 Jazzy and Ubuntu 22.04 with ROS 2 Humble.

In the laboratory, we have different Intel RealSense cameras (D435i, D435if, D456). The main differences are the IP certification on the D456 and the filter on the D435if.

These cameras can be tricky to set up. If this is your first time working with Intel RealSense cameras, we suggest creating a Distrobox environment and trying it there before changing the main operating system.

For the best possible results, we suggest using **Linux Kernel 6.14**. We tested other versions, such as 6.17, but we encountered a lot of errors when recording a ROS 2 bag.

## Installation 🔧

```bash
sudo apt install ros-$ROS_DISTRO-librealsense2*
sudo apt install ros-$ROS_DISTRO-realsense2-*
```

## Launching the camera 🚀

```bash
ros2 launch realsense2_camera rs_launch.py

ros2 launch realsense2_camera rs_launch.py pointcloud.enable:=true # To enable the pointcloud data as well. There are many parameters that you can set without editing the configuration file.
```

## Bag recording 🎥

Depending on the type of installation you have, you may also notice that the ROS 2 node outputs compressed topics. These are good for visualization, but they require a lot of computational effort.

```bash
ros2 bag record -o <bag_name> -a -x "(.*)theora(.*)|(.*)compressed(.*)"
```