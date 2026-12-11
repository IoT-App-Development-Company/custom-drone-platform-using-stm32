# Open-Source Quadcopter Drone

A complete open-source quadcopter platform featuring custom mechanical design, embedded electronics, and flight control software. This project documents the design and development of a DIY drone from the ground up, including the airframe, custom PCBs, embedded firmware, and future hardware improvements.

Whether you're interested in UAV development, embedded systems, PCB design, or robotics, this repository provides a solid foundation for learning and experimentation.

---

# Overview

The project is divided into three primary components:

- **Mechanical Design** – Custom airframe designed for lightweight construction and easy manufacturing.
- **Electronics** – Custom-designed PCBs for flight control, power distribution, and onboard peripherals.
- **Embedded Software** – Firmware responsible for sensor acquisition, flight stabilization, motor control, and communication.

The design emphasizes modularity, allowing individual components to be upgraded or replaced as the platform evolves.

---

# Features

- Open-source hardware
- Modular quadcopter design
- Custom Flight Controller PCB
- Custom Power Distribution Board (PDB)
- Dedicated lighting PCB
- Embedded flight control firmware
- 3D-printable airframe
- Designed for rapid prototyping
- Expandable architecture

---

# Mechanical Design

The airframe was designed using **Autodesk Fusion 360** with a focus on strength, low weight, and ease of assembly.

The prototype components are manufactured using a **Prusa MK3** FDM 3D printer.

### Highlights

- Lightweight frame
- Modular construction
- Easy-to-print components
- Serviceable design
- Optimized component placement
- Expandable mounting system

The CAD files can be modified to support different motor sizes, battery configurations, and payloads.

---

# Electronics

The drone uses several custom-designed PCBs developed in **KiCad**.

## Flight Controller

The Flight Controller serves as the central processing unit of the drone and interfaces with sensors, communication peripherals, and motor outputs.

Responsibilities include:

- Sensor acquisition
- Flight stabilization
- PWM generation
- Telemetry
- Safety monitoring

---

## Power Distribution Board (PDB)

The Power Distribution Board distributes battery power to all onboard electronics while providing regulated supply rails for low-voltage components.

Features include:

- Battery input
- High-current copper traces
- Voltage regulation
- Noise filtering
- Protection circuitry
- Expansion headers

---

## Lighting Module

A dedicated lighting PCB provides status indication for:

- Power status
- System state
- Flight mode
- Error indication
- Visual orientation

---

# Embedded Software

The flight firmware is written in **C++** and built using **PlatformIO**.

The software architecture is organized into reusable modules and custom libraries for easier maintenance and future expansion.

Core functionality includes:

- Flight stabilization
- Sensor fusion
- IMU processing
- Motor control
- Battery monitoring
- Failsafe handling
- Communication interfaces
- Hardware abstraction layer

The modular architecture makes it easy to integrate additional sensors and peripherals.

---

# Development Tools

- Fusion 360
- KiCad
- PlatformIO
- Visual Studio Code
- Git

---

# Project Structure

```text
Drone/
│
├── Mechanical/
│   ├── CAD
│   ├── STL
│   └── Documentation
│
├── Flight_Controller/
│   ├── Hardware
│   ├── Firmware
│   └── Documentation
│
├── Power_Distribution/
│   ├── Hardware
│   └── Documentation
│
├── Lights/
│   ├── Hardware
│   └── Firmware
│
└── Documentation/
```

---

# Future Development

This project continues to evolve, with several hardware and software improvements planned.

## Hardware Roadmap

- Design custom Electronic Speed Controllers (ESCs)
- Develop an integrated Flight Controller + PDB
- Investigate using a 3.3 V Flight Controller architecture
- Add resettable polyfuses for output protection
- Integrate regulated voltage outputs on the PDB
- Improve thermal management with active cooling
- Design the PDB as a structural component of the frame
- Increase copper thickness for higher current capability
- Evaluate more powerful microcontrollers (STM32, Raspberry Pi, ESP32)
- Add onboard internet and telemetry connectivity
- Improve EMI and power integrity

---

## Software Roadmap

Future firmware development includes:

- Crystal oscillator accuracy testing
- Capacitor optimization for oscillator stability
- Improved PID tuning
- Sensor calibration tools
- GPS navigation
- Autonomous flight modes
- Telemetry support
- Flight data logging
- Mission planning
- Real-time diagnostics
- Companion computer integration
- OTA firmware updates

---

# Goals

The long-term vision is to create a fully open-source UAV platform that combines custom hardware, embedded firmware, and mechanical design into a flexible ecosystem suitable for:

- Embedded systems learning
- PCB design practice
- UAV research
- Robotics education
- Rapid prototyping
- Commercial product development

The repository is intended to grow over time as new hardware revisions, software features, and mechanical improvements are developed.

Complete case study:
https://www.adequateinfosoft.com/case-studies/stm32-custom-drone-platform-prototype-development

For any support: https://www.iotappdevelopment.com/
