# ROS 2 Foundations & Troubleshooting Guide

## 📌 Overview
This repository serves as a knowledge base and collection of foundational scripts. It documents the core features of ROS 2, environment configuration workflows, and solutions to common industrial robotics errors.

## 🧠 Core ROS 2 Features Mastered
- **Distributed Architecture:** Nodes, Publishers, and Subscribers (`rclpy`).
- **Dynamic Configuration:** Live Parameters (`ros2 param`) for changing logic at runtime.
- **Orchestration:** Launch files (`LaunchDescription`) for multi-node execution.
- **IoT Integration:** WebSockets bridging via `rosbridge_suite` to connect Linux with HTML/JS.

## ⚙️ How to Configure the Environment
1. **WSL2 Setup:** Ensure Ubuntu 22.04 is installed on Windows.
2. **USB Passthrough:** Use `usbipd list` and `usbipd attach --wsl --busid <ID>` to connect hardware.
3. **Workspace Building:** 
   ```bash
   cd ~/ros2_ws
   colcon build
   source install/setup.bash
   ```

## 🐛 Common Errors & Fixes
- **Error:** `usbipd: error: The device is currently in use.`
  - **Fix:** Close the Arduino IDE Serial Monitor on Windows before attaching to WSL2.
- **Error:** `ModuleNotFoundError: No module named 'serial'`
  - **Fix:** Run `pip3 install pyserial` in the Ubuntu terminal.
- **Error:** `serial.serialutil.SerialException: [Errno 13] Permission denied: '/dev/ttyUSB0'`
  - **Fix:** Run `sudo chmod 666 /dev/ttyUSB0`.
- **Error:** SetuptoolsDeprecationWarning during `colcon build`.
  - **Fix:** Run `pip3 install setuptools==58.2.0`.

## 📁 Small Tasks & Projects Included
Inside the `src/basic_tasks_pkg/` directory, you will find foundational nodes demonstrating standard publishing, subscribing, and basic ROS 2 timer callbacks.
