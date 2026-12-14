# Rovero Autonomous 2D LiDAR Mapping Rover

An autonomous, holonomic indoor mapping rover built on **ROS 2**, **slam_toolbox**, and **Nav2**, with a **dual-ESP32** embedded architecture linked to a host PC over low-latency **ESP-NOW**.

Senior Project, Electrical Engineering Department, **California Polytechnic State University, San Luis Obispo** (June 2025).
**Team:** Eugenio Caruso Pasos, Garrett Jones, Timothy Kyle Chu · **Advisor:** Dr. Helen Yu

📄 **[Full Senior Project Report (Google Doc)](https://drive.google.com/open?id=1ryGk3ULGpfn9G1CTFuD7k1oECXRQiiO9cNRZ4DM7kaA)**  
🎥 **[Autonomous Mapping Test Runs (YouTube Demo)](https://www.youtube.com/watch?v=kbYRq3oNd5U)**
<p align="center">
  <img src="docs/images/completed_rovero_build.png" alt="Completed Rovero build" width="480">
  <br>
  <em>Completed Rovero build: MC200 Mecanum chassis with a top-mounted RPLIDAR C1.</em>
</p>

---

## Overview

**Rovero** is a compact (9.5" wide), low-cost omnidirectional robot that explores unknown indoor spaces on its own and builds 2D occupancy grid maps of them, with no human driving it.

Instead of carrying an expensive single-board computer for SLAM and path planning, Rovero hands that work to a host PC running ROS 2. On the robot, two ESP32 microcontrollers split the real-time jobs:

- **Sensor ESP32:** reads the 360° LiDAR, the 9-axis IMU, and the wheel encoders, and streams the data to the host.
- **Motor ESP32:** receives velocity commands and runs closed-loop control of the four drive motors.

Both talk to the host peer-to-peer over 2.4 GHz **ESP-NOW**.

---

## Mapping Results

Occupancy grid maps generated autonomously by Rovero with slam_toolbox and Nav2-driven exploration.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/hallway_example.png" alt="Hallway map" width="100%">
      <br><em>Hallway</em>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/room_example.png" alt="Room map" width="100%">
      <br><em>Room</em>
    </td>
  </tr>
</table>

---

## SLAM & Navigation

The host PC receives the rover's LiDAR scans, IMU orientation, and wheel odometry over the ESP-NOW bridge. **slam_toolbox** combines them to build the occupancy grid and track the rover's position in real time. **Nav2** plans paths through the known free space and sends velocity commands back to the rover, which lets it keep exploring until the area is mapped.

<p align="center">
  <img src="docs/images/slam_nav2.png" alt="Live SLAM and Nav2 in RViz" width="340">
  <br>
  <em>Live view in RViz: LiDAR scan points, the rover's pose (red arrow), and the Nav2 planned path (green).</em>
</p>

---

## System Architecture

<p align="center">
  <img src="docs/images/system_block_diagram.png" alt="System block diagram" width="720">
  <br>
  <em>Onboard real-time embedded control (left) and off-board ROS 2 SLAM and navigation (right).</em>
</p>

### Hardware Stack

| Subsystem | Component / Specification | Role |
| :--- | :--- | :--- |
| **Chassis & Drive** | MC200 4-wheel Mecanum chassis (9.5" wide) | Omnidirectional (holonomic) indoor mobility |
| **Motors & Encoders** | 4× high-torque brushed DC motors with Hall-effect encoders | Velocity and odometry feedback |
| **Motor Drivers** | DROK + L298 dual H-bridge controllers | PWM speed and direction control |
| **Onboard Compute** | 2× ESP32 (C/C++ via PlatformIO) | Dedicated sensor acquisition and motor control |
| **2D LiDAR** | Slamtec RPLIDAR C1 (360°, 12 m range, 10 Hz, 5 kHz sample rate) | Laser scanning over DMA UART (115200 baud) |
| **IMU** | TDK InvenSense ICM-20948 (9-axis MEMS + on-chip DMP) | 100 Hz quaternion orientation over I²C, mounted on nylon standoffs for isolation |
| **Wireless Link** | 2.4 GHz ESP-NOW (peer-to-peer) | Low-latency bridge between rover and host PC |
| **Power** | 12 V 5200 mAh battery pack + buck regulation | Over 1 hour of continuous autonomous operation |

---

## Repository Structure

```text
autonomous_mapping_rover/
├── Data Transmitter/   # Sensor ESP32 firmware: RPLIDAR C1 DMA UART parsing, ICM-20948 DMP polling over I²C, ESP-NOW transmission
├── ESP Station/        # Ground-station ESP32: bridges ESP-NOW traffic to the host PC over USB serial
├── Motor Controller/   # Motor ESP32 firmware: encoder feedback, closed-loop PWM control, Mecanum kinematics
├── control_node/       # ROS 2 package: serial bridge, odometry/IMU/scan publishers, slam_toolbox and Nav2 integration
├── docs/               # Images and supporting documentation
└── README.md
```
