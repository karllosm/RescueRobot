# Rescue Line Robot

An autonomous rescue robot developed for the **Brazilian Robotics Olympiad (OBR)**, specifically for the Rescue Line category.

The project focuses on designing and building a robot capable of autonomously navigating a line-following course, identifying environmental elements, overcoming obstacles and performing rescue-related tasks.

**Project Status:** In Development
**Target Competition:** OBR 2027 – Rescue Line

---

## Overview

The Rescue Line Robot is an autonomous mobile robot designed to compete in rescue robotics challenges. Its development involves mechanical design, electronics, embedded systems, sensor integration and computer vision.

The robot is being developed with a modular architecture, allowing different subsystems to be independently designed, tested and improved.

The main objective is to build a reliable and adaptable platform capable of handling the challenges of the OBR Rescue Line competition.

## Main Features

- Autonomous line following using multiple infrared sensors.
- PID-based motor control.
- Color detection for identifying specific track elements.
- IMU integration for orientation and movement control.
- Computer vision for object identification and rescue-related tasks.
- Servo-controlled mechanisms for object manipulation.
- Modular electronic and mechanical architecture.

## Hardware

The current hardware architecture is based on the following components:

| Component            | Function                                  |
| -------------------- | ----------------------------------------- |
| ESP32-S3             | Main embedded control system              |
| Raspberry Pi 5 (8GB) | Computer vision and high-level processing |
| TB6612FNG            | Dual H-bridge motor drivers               |
| Infrared sensors     | Line detection                            |
| TCS34725             | Color detection                           |
| I2C Multiplexer      | Multiple I2C devices                      |
| MPU9250              | Orientation and motion sensing            |
| Servo motors         | Rescue mechanism control                  |
| DC geared motors     | Robot locomotion                          |

*Hardware specifications and component selection may change during development.*

## Mechanical Design

The robot's mechanical structure is being developed using CAD software, with a focus on:

- Compact chassis design.
- Motor and transmission positioning.
- Sensor mounting and alignment.
- Battery and electronics placement.
- Center of mass optimization.
- Modular components for easier maintenance and upgrades.

Most structural components are intended to be manufactured using 3D printing.

## Electronics and PCB Development

The electronic system is being designed around dedicated modules for different robot functions.

The development includes:

- ESP32-S3 control board.
- Motor driver circuitry.
- Sensor connections and interfaces.
- I2C communication infrastructure.
- Power distribution and management.

Separate electronic modules are being considered to simplify PCB routing, troubleshooting and future modifications.

## Software Architecture

The software will be divided into independent subsystems to simplify development and testing.

Planned subsystems include:

1. **Line Following:** Sensor acquisition and PID control.
2. **Motor Control:** Speed and direction management.
3. **Sensor Processing:** Infrared and color sensor readings.
4. **Motion Control:** Orientation and movement corrections using the IMU.
5. **Computer Vision:** Image processing and object identification.
6. **Rescue Mechanism:** Servo control and object manipulation.

## Repository Structure

```text
RescueRobot/
│
├── CAD/
│   ├── Chassis/
│   ├── Components/
│   └── Assemblies/
│
├── PCB/
│   ├── Main_Controller/
│   └── Motor_Driver/
│
├── Firmware/
│   ├── Line_Follower/
│   ├── Motor_Control/
│   └── Sensors/
│
│
├── Documentation/
│
└── README.md
```

*The repository structure will evolve as development progresses.*

## Project Goals

The primary goal is to develop a competitive Rescue Line robot capable of reaching the national stage of the Brazilian Robotics Olympiad in 2027.

Beyond the competition itself, this project is an opportunity to explore practical applications of robotics, embedded systems, electronics, mechanical engineering and autonomous navigation.

## Documentation and Progress

Development updates, CAD models, PCB designs, technical documentation and experiments will be published in this repository as the project progresses.

---

**Developed by Karllos Miguel Oliveira dos Santos**

Electrotechnics Student | Robotics and Embedded Systems

[GitHub](https://github.com/karllosm)
