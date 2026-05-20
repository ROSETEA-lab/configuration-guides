# Microstrain Inertial Measurement Unit

> ⚠️ This guide was tested on Ubuntu 24.04 with ROS 2 Jazzy and Ubuntu 22.04 with ROS 2 Humble.

After a bad experience with a Wit Motion IMU, we opted for the MicroStrain 3DM-GX5-AHRS IMUs.

To configure the IMU, you need a Windows laptop to set up the magnetometer compensation values. You can find the official guide [here](https://github.com/LORD-MicroStrain/microstrain_inertial?tab=readme-ov-file).

## Installation 🔧

```bash
sudo apt-get update && sudo apt-get install ros-$ROS_DISTRO-microstrain-inertial-driver 
sudo apt-get update && sudo apt-get install ros-$ROS_DISTRO-microstrain-inertial-rqt 
```

## Configure the machine 🛠️
You need to set up the udev rules. The file must be saved in <b>/etc/udev/rules.d/100-microstrain.rules</b>, and its content is the following:

```bash
# Convenience rule for GX and GQ Devices
# Uncomment this line if you want the legacy rule which will set up a single link to /dev/microstrain. If more than one device is connected, this rule will get continuously overridden which is why it is commented out by default
#SUBSYSTEM=="tty", SUBSYSTEMS=="usb", ATTRS{product}=="Lord Inertial Sensor", SYMLINK="microstrain", MODE="0666"

# Convenience rule that will register a single device to /dev/microstrain_main, /dev/microstrain_aux, or /dev/microstrain_rtk.
# This link will get continuously overridden if you have multiple devices, in which case you should use the symlinks below that will symlink by serial number
SUBSYSTEM=="tty", ATTRS{idVendor}=="199b", ATTRS{idProduct}=="3065", ATTRS{manufacturer}=="Lord Microstrain", PROGRAM="/bin/sh -c 'echo %s{serial} | sed s/^0000.*/main/g | sed s/^2-00.*/aux/g | sed -e s/[[:space:]]/_/g | tr -s _'", SYMLINK+="microstrain_%c", MODE="0666"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", ATTRS{manufacturer}=="Lord Microstrain", PROGRAM="/bin/sh -c 'echo %s{serial} | sed s/^0000.*/main/g | sed s/^2-00.*/aux/g | sed -e s/[[:space:]]/_/g | tr -s _'", SYMLINK+="microstrain_%c", MODE="0666"

# Rule to create links for multiple different devices
SUBSYSTEM=="tty", ATTRS{idVendor}=="199b", ATTRS{idProduct}=="3065", ATTRS{manufacturer}=="Lord Microstrain", PROGRAM="/bin/sh -c 'echo %s{serial} | sed s/^0000/main/g | sed s/^2-00/aux/g | sed -e s/[[:space:]]/_/g | tr -s _'", SYMLINK+="microstrain_%c", MODE="0666"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", ATTRS{manufacturer}=="Lord Microstrain", PROGRAM="/bin/sh -c 'echo %s{serial} | sed s/^0000/main/g | sed s/^2-00/aux/g | sed -e s/[[:space:]]/_/g | tr -s _'", SYMLINK+="microstrain_%c", MODE="0666"
```

After this, restart the computer and you will be able to use the IMU.

## Launch the IMU 🚀
```bash
ros2 launch microstrain_inertial_driver microstrain_launch.py
```