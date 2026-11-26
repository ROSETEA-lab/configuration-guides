# Hesai QT128 LiDAR Configuration Guide (ROS 2)

Configuration and integration guide for the **Hesai QT128** LiDAR on ROS 2 using the official [HesaiLidar_ROS_2.0](https://github.com/HesaiTechnology/HesaiLidar_ROS_2.0) driver.

---

## 1. Driver Installation & Build 🔧 🛠️

Clone the official repository into your ROS 2 workspace (including submodules) and compile the package:

```bash
mkdir -p ~/ros2_ws/hesai/src
cd ~/ros2_ws/hesai/src
git clone --recurse-submodules https://github.com/HesaiTechnology/HesaiLidar_ROS_2.0.git
```

Install dependencies and build the workspace:

```bash
cd ~/ros2_ws/hesai
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

---

## 2. Network Setup 🔧

Before launching the driver, configure your PC's Ethernet network interface to communicate properly with the sensor.

* **PC IP Address:** Any address in the `192.168.1.x` subnet **except** `192.168.1.201` (reserved for the LiDAR) and `192.168.1.1` (Gateway). Recommended example: `192.168.1.50`.
* **Gateway:** `192.168.1.1`
* **Netmask:** `255.255.255.0`
* **LiDAR IP Address:** `192.168.1.201`

### Sensor Web Interface 🌐
Once the network is configured, you can check the LiDAR status and parameters via web browser by navigating to:
* **Main Dashboard:** [http://192.168.1.201/](http://192.168.1.201/)
* **Angle Configuration (Angle Correction):** [http://192.168.1.201/config_angle.html](http://192.168.1.201/config_angle.html)

---

## 3. Angle Correction File 📐

The angle calibration file is mandatory for the driver to correctly convert raw data packets into a point cloud (`/lidar_points`).

1. Download the specific file for the QT128 model from the [Hesai Official Portal](https://www.hesaitech.com/downloads/#qt128) or directly from the sensor's Web GUI ([http://192.168.1.201/config_angle.html](http://192.168.1.201/config_angle.html)).
2. Place the file inside your ROS workspace (for example, in the `params/` folder inside the package).
3. Ensure the absolute path is correctly set in the YAML configuration file under the `correction_file_path` parameter.

---

## 4. YAML Configuration File (`config.yaml`) 🔧

Below is the complete and tested configuration file used to run the Hesai QT128 LiDAR with ROS 2:

```yaml
lidar:
- driver:
      use_gpu: false
      source_type: 1 # 1: real-time lidar connection, 2: pcap, 3: packet rosbag, 4: serial
      lidar_udp_type:
        device_ip_address: 192.168.1.201
        udp_port: 2368 # UDP destination port
        ptc_port: 9347 # PTC port of lidar
        multicast_ip_address: ""

        use_ptc_connected: true
        host_ptc_port: 0
        correction_file_path: "/home/mattia/ros2_ws/hesai/src/HesaiLidar_ROS_2.0/params/QT128_Angle_Correction_File-1.csv"
        firetimes_path: ""

        recv_point_cloud_timeout: -1
        ptc_connect_timeout: -1

        host_ip_address: ""
        fault_message_port: 0

        standby_mode: -1
        speed: -1
        ptc_mode: 0
        certFile: ""
        privateKeyFile: ""
        caFile: ""

      use_timestamp_type: 0
      frame_start_azimuth: 0
      thread_num: 4
      transform_flag: false
      x: 0
      y: 0
      z: 0
      roll: 0
      pitch: 0
      yaw: 0
      fov_start: -1
      fov_end: -1
      channel_fov_filter_path: ""
      multi_fov_filter_ranges: ""
      enable_packet_loss_tool: true
      distance_correction_flag: false
      xt_spot_correction: false
      device_udp_src_port: 0
      device_fault_port: 0
      frame_frequency: 0
      default_frame_frequency: 10.0
      echo_mode_filter: 0

    ros:
      ros_frame_id: hesai_lidar
      ros_recv_packet_topic: /lidar_packets
      ros_send_packet_topic: /lidar_packets
      ros_send_point_cloud_topic: /lidar_points
      ros_send_imu_topic: /lidar_imu
      ros_send_packet_loss_topic: /lidar_packets_loss
      send_packet_ros: false
      send_point_cloud_ros: true
      send_imu_ros: true
```

---

## 5. Launching the Driver 🚀

Source your workspace and start the driver node (which also opens RViz2 automatically):

```bash
source ~/ros2_ws/hesai/install/setup.bash
ros2 launch hesai_ros_driver start.py
```

*(Note: If you want to run the driver node without RViz2, you can execute `ros2 run hesai_ros_driver hesai_ros_driver_node` instead).*

---

## 6. Hardware Notes & Thermal Behavior 📝

* **Operating Temperature:** During prolonged operation, the sensor body naturally heats up. This is a normal behavior: after about **2 hours of operation**, the surface temperature stabilizes around **50°C**. Ensure proper ventilation if the sensor is mounted inside closed enclosures or chassis.