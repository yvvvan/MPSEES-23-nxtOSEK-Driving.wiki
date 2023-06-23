# ORB SLAM on the Raspi

This document details how to install and use ORB-SLAM on the Raspberry Pi 4.

## Installation

1. Install Dependencies
```Shell
sudo apt install \
	cmake \
	build-essential \
	libboost-all-dev libboost-dev \
	libssl-dev \
	libpython2.7-dev \
	libeigen3-dev \
	libopencv-dev \
	libgstreamer-opencv1.0-0 \
	gstreamer1.0-opencv
```
2. Install Pangolin
```Shell
git clone https://github.com/stevenlovegrove/Pangolin
cd Pangolin/
./scripts/install_prerequisites.sh recommended

cmake -B build
cmake --build build
```
3. Install ORB-SLAM3
```
git clone https://github.com/UZ-SLAMLab/ORB_SLAM3.git ORB_SLAM3
cd ORB_SLAM3
chmod +x build.sh
sed -i 's/++11/++14/g' CMakeLists.txt
./build.sh
```
