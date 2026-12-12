# Rovero — Autonomous 2D LiDAR Mapping Rover

An autonomous, holonomic indoor mapping rover built with **ROS 2**, **slam_toolbox**, **Nav2**, and a **dual-ESP32** embedded architecture communicating over low-latency **ESP-NOW**.

Developed as a Senior Project in the Electrical Engineering Department at **California Polytechnic State University, San Luis Obispo** (June 2025) by **Eugenio Caruso Pasos**, **Garrett Jones**, and **Timothy Kyle Chu** (Advisor: Dr. Helen Yu).

📄 **[Full Senior Project Report (Google Doc)](https://drive.google.com/open?id=1ryGk3ULGpfn9G1CTFuD7k1oECXRQiiO9cNRZ4DM7kaA)**

---

## Overview

**Rovero** is a compact (9.5" width), low-cost omnidirectional mobile robot designed to autonomously explore and generate 2D occupancy grid maps of unknown indoor environments without human intervention. 

Rather than running heavy SLAM and path-planning workloads on an expensive onboard single-board computer, Rovero offloads computation to a host PC running ROS 2. Onboard, two coordinated ESP32 microcontrollers handle real-time sensor acquisition (360° 2D LiDAR, 9-axis IMU, and Hall-effect wheel encoders) and closed-loop motor actuation, streaming telemetry and receiving velocity commands peer-to-peer over 2.4 GHz **ESP-NOW**.

![Completed Rovero Build](docs/images/completed_rovero_build.png)
*Figure 4.3: Completed Rovero hardware build featuring the MC200 Mecanum chassis and top-mounted RPLIDAR C1.*

---

## System Architecture

![System Block Diagram](docs/images/system_block_diagram.png)
*Figure 4.2: High-level system architecture separating onboard embedded real-time control from offboard ROS 2 SLAM and navigation.*

### Hardware Stack
| Subsystem | Component / Specification | Role |
| :--- | :--- | :--- |
| **Chassis & Drive** | MC200 4-Wheel Mecanum Chassis (9.5" width) | Omnidirectional (holonomic) indoor mobility |
| **Motors & Encoders** | 4× High-torque brushed DC motors with Hall-effect encoders | Velocity & odometry feedback |
| **Motor Drivers** | DROK + L298 Dual H-Bridge Controllers | PWM speed & direction actuation |
| **Onboard Compute** | Dual ESP32 Microcontrollers (C/C++ via PlatformIO) | Dedicated sensor acquisition & motor control |
| **2D LiDAR** | Slamtec RPLIDAR C1 (360°, 12 m range, 10 Hz, 5 kHz sample rate) | Environmental laser scanning via DMA UART (115200 baud) |
| **IMU** | TDK InvenSense ICM-20948 (9-Axis MEMS + on-chip DMP) | 100 Hz quaternion orientation via I²C (isolated on nylon standoffs) |
| **Wireless Link** | 2.4 GHz ESP-NOW (Peer-to-Peer) | Low-latency wireless bridge between rover and host PC |
| **Power** | 12V 5200 mAh Battery Pack + Buck Regulation | >1 hour continuous autonomous operation |

![Informational Circuit Diagram](docs/images/circuit_diagram.png)
*Figure 4.5: Electrical wiring and power/signal distribution across the dual-ESP32 architecture.*

---

## Repository Structure

This repository is organized into four main modules corresponding to the onboard firmware, wireless ground-station bridge, and ROS 2 autonomy stack:

```text
autonomous_mapping_rover/
├── Data Transmitter/   # Onboard Sensor ESP32 firmware: DMA UART parsing for RPLIDAR C1, I²C polling for ICM-20948 DMP, and ESP-NOW packet transmission
├── Motor Controller/   # Onboard Actuator ESP32 firmware: PWM generation, H-bridge direction logic, Hall encoder ISR odometry, and Mecanum inverse kinematics
├── ESP Station/        # Host-side USB-to-ESP-NOW transceiver firmware bridging serial frames between the PC and the rover
└── control_node/       # Host PC ROS 2 package: serial bridge, /scan & /odom publishers, complementary filter, frontier exploration, and Nav2/slam_toolbox configs
