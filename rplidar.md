# RPLiDAR A3

> ⚠️ This guide was tested on Ubuntu 22.04 with ROS2 Humble.

> This LiDAR is listed for indoor and outdoor use, but based on our testing we recommend using it indoors only. 🏠

## Installation 🔧
For this package, we fixed a couple of issues in the official ROS driver repository provided by the vendor. 
```bash
mkdir ~/git # Create a git folder
cd ~/git
git clone -b ros2 [https://github.com/mattiadutto/rplidar_ros.git](https://github.com/mattiadutto/rplidar_ros.git)
ln -s ~/git/rplidar_ros <path_of_your_ros2_workspace>
```

## Build the workspace 🛠️
```bash
cd <path_of_your_ros2_workspace>
colcon build && . install/setup.bash
```

## Launching the LiDAR 🚀
```bash
ros2 launch rplidar_ros2 view_rplidar_a3_launch.py
```