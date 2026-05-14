# Zed 📷

> ⚠️  This guide was tested on Ubuntu 24.04 with ROS2 Jazzy.

Zed is a brand of RGB-D cameras; this type of camera is capable of computing the distance between the camera and a pixel within the image. 

In the lab, we have a Zed2i; this camera is part of the USB series, so you don't need the custom acquisition card. 

To use Zed software and take advantage of AI features, you need to have a PC equipped with an Nvidia GPU or an Nvidia Jetson / Thor unit. We didn't try to configure the camera by using the [zed-open-capture](https://github.com/stereolabs/zed-open-capture) repository, which allows recording data on a PC without a discrete GPU.

During our test, we found issues when configuring the Nvidia Driver and the CUDA together, since some versions of the driver are not supported by the CUDA. If it is the first time that you are configuring the Zed camera, we suggest trying to use a distrobox or Docker environment so that you do not break the main system configuration.

## Remove Nvidia and Cuda 🗑️
```bash
sudo apt --purge remove "*cuda*" "*cublas*" "*cufft*" "*curand*" "*cusolver*" "*cusparse*" "*cufile*" "*npp*" "*nvjpeg*" "nsight*" "*nvvm*" "*nvptx*" "libcudnn*"

sudo apt-get remove --purge '^nvidia-.*'
```

## Install Nvidia Driver 🛠️
```bash
sudo add-apt-repository ppa:graphics-drivers/ppa # Add the graphics driver repository
sudo ubuntu-drivers devices # Tell the OS to search for all the available drivers
sudo ubuntu-drivers autoinstall # It will automatically install the latest version of the Nvidia Driver

sudo reboot now # So in this way nvdia-smi command will work.
```

## Install CUDA 🛠️
For installing CUDA, you also have the option of installing it while you are installing the Zed SDK.
```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get install cuda-toolkit-13-1
export PATH=/usr/local/cuda-13.1/bin:$PATH > ~/.bashrc # With ~/.bashrc it will be saved to the bash file. 
export LD_LIBRARY_PATH=/usr/local/cuda-13.1/lib64:$LD_LIBRARY_PATH > ~/.bashrc
```
If you have added the `> ~/.bashrc`, you have to open a new terminal, and CUDA will be recognised correctly.

## Install ZED SDK 🔧
The official guide is [here](https://www.stereolabs.com/docs/development/zed-sdk/linux)!

For installing the SDK, you have to check which version of the OS you have and the version of CUDA. For CUDA, you can run `nvcc -V`. Download the SDK from [here](https://www.stereolabs.com/en-it/developers/release). 

And later you have to do:
```bash

cd path/to/download/folder

sudo apt install zstd -y # It is required to unzip the SDK. 

chmod +x ZED_SDK_UbuntuXX_cudaYY.Y_vZ.Z.Z.zstd.run
./ZED_SDK_UbuntuXX_cudaYY.Y_vZ.Z.Z.zstd.run
```
You will have to answer a couple of questions; we suggest saying yes (y). Installing and configuring the AI models can require some time. 

## Check it ✅
You can run Zed Diagnostic or Zed Studio to see if the camera is recognised and if it is working correctly.

## Install ROS2 Wrapper 🤖
Keep in mind that different versions of the SDK may require different versions of the ROS2 wrapper. Official installation guide is [here](https://github.com/stereolabs/zed-ros2-wrapper)

`sudo apt install python3-rosdep -y`: required for the configuration of ROS2 Wrapper.

```bash
mkdir -p ~/ros2_ws/zed/src # create your workspace if it does not exist
cd ~/ros2_ws/zed/src # use your current ros2 workspace folder
git clone https://github.com/stereolabs/zed-ros2-wrapper.git
cd ..
sudo apt update
rosdep update
rosdep install --from-paths src --ignore-src -r -y # install dependencies
colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release --parallel-workers $(nproc) # build the workspace
```

## Launching the camera 🚀
`ros2 launch zed_wrapper zed_camera.launch.py camera_model:=<camera_model>`, where the `<camera_model>` is the model of the camera.
