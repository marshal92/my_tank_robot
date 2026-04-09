# Linorobot2 (Custom Tracked Base Edition)

This repository is a heavily modified fork of the original [linorobot2](https://github.com/linorobot/linorobot2) package. It has been specifically adapted to serve as the foundational hardware and simulation layer for a custom **tracked mobile robot (skid-steer)** designed for research and operation in hazardous environments.

While high-level autonomous navigation, digital twin integration, and mission control logic are handled in a separate repository (`fcm_project`), this package is strictly responsible for the robot's "body": URDF, kinematics, sensor fusion, and simulation environments.

## Project Ecosystem

To run the complete robotic system, this package works in tandem with two other custom repositories:
1. **[tankbot_esp32]** - Custom firmware written from scratch for the ESP32-S3 microcontroller. Handles hard real-time PID motor control and quadrature encoder interrupts.
2. **[linorobot2]** *(This Repo)* - The ROS 2 hardware interface, EKF sensor fusion, URDF descriptions, and Gazebo simulation models.
3. **[fcm_project]** - The "brain" of the robot. Contains Nav2 configurations, ALARA radiation safety algorithms, Digital Twin (Foxglove) integration, and Mission Control dispatchers.

## Core Modifications in this Fork
- **Custom URDF:** Replaced standard 2WD/4WD models with a custom tracked chassis model optimized for Gazebo simulation.
- **Skid-Steer Kinematics:** Adjusted `robot_localization` (EKF) configurations and control parameters to accurately reflect the slip-heavy nature of tracked differential drives.
- **Sensor Integration:** Pre-configured TF trees and bringup scripts for 3D LiDAR and RealSense depth cameras.
- **Micro-ROS Optimization:** Tuned agent parameters to ensure stable serial communication with the custom ESP32 firmware.

## Hardware Architecture

The system is built on a split Edge-Fog architecture. This package (`linorobot2`) runs on the **Raspberry Pi 5 (Fog layer)**, acting as the bridge between the low-level microcontroller and the remote Base Station.

## Installation and Bringup

Tested on **Ubuntu 24.04** and **ROS 2 Jazzy**.

```bash
# 1. Clone the repository into your workspace
cd ~/ros2_ws/src
git clone <link>

# 2. Build the workspace
cd ~/ros2_ws
colcon build --packages-select linorobot2_description linorobot2_base linorobot2_gazebo

# 3. Source the environment
source install/setup.bash

Launching the Real Robot Base

To start the hardware interface (Micro-ROS agent), EKF, and static transforms:
Bash

ros2 launch linorobot2_base bringup.launch.py

Launching the Simulation

To spawn the tracked robot in an empty Gazebo world for kinematics testing:
Bash

ros2 launch linorobot2_gazebo gazebo.launch.py

## Troubleshooting Guide
1. Changes to URDF or parameters are not taking effect

Always rebuild your workspace and re-source after modifying .xacro or .yaml files:
Bash

cd ~/ros2_ws
colcon build
source install/setup.bash

2. [slam_toolbox]: Message Filter dropping message: frame 'laser'

If you are running the high-level SLAM node and see this warning, increase the transform_timeout (e.g., by 0.1) in your SLAM configuration file until the TF tree catches up with the sensor data.
3. target_frame - frame does not exist

Check your custom <robot_type>.properties.urdf.xacro. Ensure there are no syntax errors, missing tags, or incorrect decimal separators in the joint definitions.
4. Micro-ROS Agent fails to connect to ESP32

If the ESP32 is flashing but not connecting, ensure the serial port permissions are set (sudo chmod a+rw /dev/ttyUSB0) and check that the baud rates match between the ESP32 firmware and the agent launch file.

Special thanks to the original linorobot2 authors for providing a robust and extensible ROS 2 framework.

