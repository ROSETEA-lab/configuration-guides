# RoboSense LiDAR

> ⚠️ This guide was tested on Ubuntu 24.04 with ROS 2 Jazzy and Ubuntu 22.04 with ROS 2 Humble.

> To use this device, you need an Ethernet port on your computer. This can also be provided through an adapter.

In the laboratory, we use the HS16, a 16-plane 3D LiDAR with evenly spaced laser channels, and the HS32F70, a 32-plane LiDAR capable of detecting objects very close to the sensor. 📡

## Installation 🔧
Install the required libraries:

```bash
sudo apt-get install -y libyaml-cpp-dev libpcap-dev
```

## Install the driver 🔧
```bash
mkdir ~/git
cd ~/git

git clone https://github.com/RoboSense-LiDAR/rslidar_msg
git clone https://github.com/RoboSense-LiDAR/rslidar_sdk

cd rslidar_sdk

git submodule init
git submodule update

ln -s ~/git/rslidar_sdk <path_of_your_ros2_workspace>
ln -s ~/git/rslidar_msg <path_of_your_ros2_workspace>
```

## Configure the system
Before building the packages, you need to configure the `config.yaml` file and set the `lidar_type` parameter to `RSHELIOS_16P` for the HS16 or `RSHELIOS` for the HS32F70.

## Build the workspace 🛠️
```bash
cd <path_of_your_ros2_workspace>
colcon build && . install/setup.bash
```

## Configure the network 🛠️
You need to configure the Ethernet interface on your machine. Set the IP address manually to `192.168.1.102` and set the subnet mask to `255.255.255.0`.

## Launch the LiDAR 🚀
```bash
ros2 launch rslidar_sdk start.py
```

## ⚠️ Runtime error: `ERRCODE_MSOPTIMEOUT`
This error is caused by the firewall settings. The fix is:

```bash
sudo ufw disable
sudo ufw allow 6699/udp
sudo ufw allow 7788/udp
```