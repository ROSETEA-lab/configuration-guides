# Emlid GPS 📡

> ⚠️ This guide was tested on Ubuntu 22.04 with ROS2 Humble.

In the lab, we have one Emlid Reach RS+ (base) and a couple of Emlid Reach M+ units (rovers). With this setup, we can obtain GPS-RTK. To configure the communication between the base and the rover, we suggest using either the mobile app or the web interface, which is available only after setting up their Wi-Fi network. 

## Installation 🔧
For this package, we fixed a couple of issues in the official ROS driver repository provided by the vendor.

```bash
mkdir ~/git
cd ~/git
git clone -b ros2 https://github.com/ROSETEA-lab/nmea_navsat_driver
ln -s ~/git/nmea_navsat_driver <path_of_your_ros2_workspace>
```

Install the transformation packages:
```bash
sudo apt install ros-humble-tf-transformations
sudo apt install python3-pip 
sudo pip3 install transforms3d
```

### ⚠️ Installation error
If, when launching the system, you get the following error: <em>AttributeError: module 'serial' has no attribute 'SerialException'</em>, this solution is for you:

```bash
sudo pip3 uninstall serial # this library makes conflits with pyserial
sudo pip3 install pyserial 
```

## Configure the YAML file
Open `~/git/nmea_navsat_driver/config/nmea_serial_driver.yaml` and set the port to the value you can find with `ls /dev/tty`. If the system does not give you read permission, you can set it with `sudo chmod 666 /dev/<port_name>`. If you have no other devices connected, the port name is generally `/dev/ttyACM0`.

## Build the workspace 🛠️
```bash
cd <path_of_your_ros2_workspace>
colcon build && . install/setup.bash
```

## Launch the GPS on the rover 🚀
Concerning the base, it is connecting automatically.
```bash
ros2 launch nmea_navsat_driver nmea_serial_driver.launch.py
```