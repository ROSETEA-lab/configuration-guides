# Velodyne VLP-16
> ⚠️ This guide was tested on Ubuntu 22.04 with ROS 2 Humble.

> To use this device, you need an Ethernet port on your computer. This can also be provided through an adapter.

In the lab, we have a Velodyne PUCK VLP-16. It is a 3D LiDAR with 16 evenly spaced laser channels, and it can detect objects up to 100 m away.

## Installation 🔧

```bash
sudo apt install ros-$ROS_DISTRO-velodyne*
```

## Configure the system 🛠️
You need to configure the Ethernet interface on your machine. Set the IP address manually and choose any address in the `192.168.1.0/24` network except the following: `192.168.1.0`, `192.168.1.201` (the current address of the Velodyne), `192.168.1.254`, and `192.168.1.255`. You also need to set the subnet mask to `255.255.255.0`.

## Launch the LiDAR 🚀
```bash
ros2 launch velodyne velodyne-all-nodes-VLP16-launch.py
```