# LiDAR Navigation Workspace

A complete ROS2 workspace for LiDAR-based SLAM, localization, and navigation using Livox Mid360 LiDAR.

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## 📦 Packages Included

### 1. **FAST_LIO** - Fast LiDAR-Inertial Odometry
Real-time LiDAR-inertial odometry for fast-motion, noisy environments. Supports Livox and traditional spinning LiDARs.
- [Documentation](FAST_LIO/README.md)

### 2. **FAST_LIO_LOCALIZATION** - Localization Framework
Re-localization in pre-built maps with global localization and pose correction.
- [Documentation](FAST_LIO_LOCALIZATION/README.md)

### 3. **pcd2pgm** - Point Cloud to Grid Map Converter
Converts PCD point cloud maps to PGM format for ROS2 Navigation stack.
- [Documentation](pcd2pgm/README.md)

### 4. **livox_ros_driver2** - Livox LiDAR Driver
ROS2 driver for Livox LiDAR sensors (Avia, Horizon, Mid-360, etc.)

---

## 🚀 Quick Start

### Prerequisites

- **OS**: Ubuntu 22.04 (or 20.04)
- **ROS2**: Humble (or Foxy/Galactic)
- **Python**: 3.8+
- **Hardware**: Livox Mid360 LiDAR (or compatible)

### System Dependencies

```bash
sudo apt update
sudo apt install -y \
    ros-humble-desktop \
    ros-humble-pcl-ros \
    ros-humble-pcl-conversions \
    ros-humble-tf2-eigen \
    ros-humble-nav2-map-server \
    python3-pip \
    python3-colcon-common-extensions \
    git
```

### Python Dependencies

```bash
pip3 install numpy scipy open3d
```

---

## 📥 Installation

### 1. Clone the Repository

```bash
# Create workspace
mkdir -p ~/lidar_ws/src
cd ~/lidar_ws/src

# Clone this repository
git clone --recursive https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git .
```

### 2. Initialize Submodules

```bash
# Make sure all git submodules are initialized
cd ~/lidar_ws/src
git submodule update --init --recursive
```

### 3. Install ROS Dependencies

```bash
cd ~/lidar_ws
rosdep install --from-paths src --ignore-src -r -y
```

### 4. Build the Workspace

```bash
cd ~/lidar_ws
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# Source the workspace
source install/setup.bash

# Add to .bashrc for convenience
echo "source ~/lidar_ws/install/setup.bash" >> ~/.bashrc
```

---

## 🎯 Usage Examples

### 1. Mapping with FAST_LIO

Create a new map using your Livox Mid360:

```bash
# Launch FAST_LIO mapping
ros2 launch fast_lio mapping_mid360.launch.py

# In another terminal, save the map
# The map will be saved as PCD file
```

See [FAST_LIO Documentation](FAST_LIO/README.md) for details.

### 2. Localization with FAST_LIO_LOCALIZATION

Localize in a pre-built map:

```bash
# Launch localization with your map
ros2 launch fast_lio_localization localization_mid360.launch.py \
    map:=/path/to/your/map.pcd

# Or with a rosbag for testing
ros2 launch fast_lio_localization localization_mid360.launch.py \
    use_bag:=true \
    bag_path:=/path/to/rosbag
```

See [FAST_LIO_LOCALIZATION Documentation](FAST_LIO_LOCALIZATION/README.md) for details.

### 3. Convert PCD to Navigation Map

Convert your PCD map to a 2D occupancy grid for navigation:

```bash
ros2 launch pcd2pgm pcd2pgm_launch.py

# In another terminal, save the map
ros2 run nav2_map_server map_saver_cli -f my_map
```

See [pcd2pgm Documentation](pcd2pgm/README.md) for details.

---

## 🗂️ Workspace Structure

```
lidar_ws/
├── src/
│   ├── FAST_LIO/              # LiDAR-Inertial Odometry
│   ├── FAST_LIO_LOCALIZATION/ # Localization Framework
│   ├── pcd2pgm/               # PCD to PGM Converter
│   ├── livox_ros_driver2/     # Livox LiDAR Driver
│   └── .gitignore             # Git ignore rules
├── build/                     # Build artifacts (ignored by git)
├── install/                   # Install space (ignored by git)
└── log/                       # Log files (ignored by git)
```

---

## 🔧 Configuration

### Livox Mid360 Topics

Default topics used by the system:
- `/livox/lidar` - Point cloud data (CustomMsg format)
- `/livox/imu` - IMU data

### Key Parameters

Each package has its own configuration files:
- **FAST_LIO**: `FAST_LIO/config/mid360.yaml`
- **FAST_LIO_LOCALIZATION**: `FAST_LIO_LOCALIZATION/config/mid360.yaml`
- **pcd2pgm**: `pcd2pgm/config/pcd2pgm.yaml`

---

## 🐛 Troubleshooting

### Build Errors

**Issue**: `Could not find 'livox_ros_driver2'`
```bash
# Make sure livox_ros_driver2 is built first
cd ~/lidar_ws
colcon build --packages-select livox_ros_driver2
source install/setup.bash
colcon build
```

**Issue**: `eigen_conversions not found`
- The packages use `tf2_eigen` instead, which is correct for ROS2

### Runtime Errors

**Issue**: No LiDAR data received
```bash
# Check if livox driver is publishing
ros2 topic list | grep livox
ros2 topic hz /livox/lidar
```

**Issue**: RViz2 plugin errors
- RViz config files have been updated for ROS2
- Make sure you're using the provided `.rviz` files

### Performance Issues

- For low-end hardware, reduce `point_filter_num` in config files
- Close unnecessary visualizations in RViz
- Reduce map publishing rate

---

## 📊 Hardware Tested

| Hardware | Status | Notes |
|----------|--------|-------|
| Livox Mid-360 | ✅ Tested | Primary target |
| Livox Avia | ✅ Compatible | Use avia.yaml configs |
| Livox Horizon | ✅ Compatible | Use horizon.yaml configs |
| Velodyne VLP-16 | ✅ Compatible | Use velodyne.yaml configs |
| Ouster OS1-64 | ✅ Compatible | Use ouster64.yaml configs |

---

## 📚 Documentation

Detailed documentation for each package:
- [FAST_LIO](FAST_LIO/README.md) - Odometry and mapping
- [FAST_LIO_LOCALIZATION](FAST_LIO_LOCALIZATION/README.md) - Localization
- [pcd2pgm](pcd2pgm/README.md) - Map conversion

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📝 License

This workspace contains multiple packages with different licenses:
- **FAST_LIO**: GPLv2 License
- **FAST_LIO_LOCALIZATION**: MIT License
- **pcd2pgm**: MIT License
- **livox_ros_driver2**: BSD License

Please check individual package LICENSE files for details.

---

## 🙏 Acknowledgments

- [FAST-LIO](https://github.com/hku-mars/FAST_LIO) by HKU Mars Lab
- [FAST-LIO-LOCALIZATION](https://github.com/HViktorTsoi/FAST_LIO_LOCALIZATION) by HViktorTsoi
- [pcd2pgm](https://github.com/LihanChen2004/pcd2pgm) by LihanChen2004
- [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2) by Livox Technology

---

## 📧 Contact

For issues and questions:
- Open an issue on GitHub
- Check individual package documentation
- Review troubleshooting section

---

## 🔄 Updates

- **2025-10-22**: Migrated all packages to ROS2 Humble
- **2025-10-22**: Added Mid360 configuration and launch files
- **2025-10-22**: Updated RViz configs for ROS2
- **2025-10-22**: Added comprehensive documentation

---

Made with ❤️ for the ROS2 community
