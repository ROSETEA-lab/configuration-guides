# Agilex Robotics 🤖

> ⚠️ This guide was tested on Ubuntu 24.04 with ROS 2 Jazzy and Ubuntu 22.04 with ROS 2 Humble.

In the laboratory, we have Scout Mini, Bunker, and Bunker Pro robots from Agilex Robotics. The official simulation software only supports Gazebo Classic and is limited to the Scout Mini and Bunker platforms. We extended support to Gazebo Harmonic (ROS 2 Jazzy) as well. You can find the repository [here](https://github.com/mattiadutto/ugv_gazebo_sim). 🤖

This guide does not cover how to set up the simulation environment.

## Installation 🔧
Install the required package from apt:

```bash
sudo apt-get install libasio-dev
```

```bash
mkdir ~/git
cd ~/git

git clone https://github.com/ROSETEA-lab/ugv_sdk.git

ln -s ~/git/ugv_sdk <path_of_your_ros2_workspace>/src/ugv_sdk
# Scout Mini case
git clone https://github.com/ROSETEA-lab/scout_ros2 

ln -s ~/git/scout_ros2/scout_base <path_of_your_ros2_workspace>/scout_base
ln -s ~/git/scout_ros2/scout_msgs <path_of_your_ros2_workspace>/src/scout_msgs
# Bunker and Bunker Pro case under Humble
git clone https://github.com/ROSETEA-lab/bunker_ros2
# Bunker and Bunker Pro case under Jazzy
git clone -b jazzy https://github.com/agilexrobotics/bunker_ros2/

ln -s ~/git/bunker_ros2/scout_base <path_of_your_ros2_workspace>/bunker_base
ln -s ~/git/bunker_ros2/scout_msgs <path_of_your_ros2_workspace>/src/bunker_msgs
```

## Build the workspace 🛠️
```bash
cd <path_of_your_ros2_workspace>
colcon build && . install/setup.bash
```

## Activate communication between the robot and the PC
Activate the communication:

```bash
sudo modprobe gs_usb # You have to do this every time.
sudo ip link set can0 up type can bitrate 500000
```

If there are no errors, you can see the device listed by running `ifconfig -a`.

## CAN connection
```bash
sudo apt install can-utils

# Test the can connection (optional)
candump can0 # Receiving data from can0
cansend can0 001#1122334455667788 # Send data to can0
```

Bring up the robot connection with the PC:

```bash
. ~/git/ugv_dsk/scripts/setup_can2usb.bash # The first time

. ~/git/ugv_dsk/scripts/bringup_can2usb_500k.bash # The others times
```

## Launch the robot 🚀
```bash

ros2 launch scout_base scout_mini_base.launch.py # For the Scout Mini
ros2 launch bunker_base bunker_base.launch.py # For the Bunker and Bunker Pro
```
