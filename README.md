# Arduino-Based-Gas-Leak-and-Smoke-Detection-Alarm-System
An early warning system for gas leaks and smoke detection using Arduino Uno, MQ-2, MQ-6 sensors, and an active buzzer.

# Overview
This project aims to improve safety by detecting gas leaks and smoke at an early stage. The system utilizes MQ-2 and MQ-6 sensors connected to an Arduino Uno to continuously monitor environmental conditions.

When the concentration of gas or smoke exceeds predefined thresholds, the system immediately activates an audible alarm through a buzzer, allowing users to respond before a hazardous situation escalates.

Features
- Real-time gas leak monitoring
- Smoke detection and early fire warning
- Audible alarm system using active buzzer
- Adjustable detection thresholds
- Low-cost and easy-to-deploy design
- Suitable for household and small industrial environments

# Hardware Components
| Component | Purpose |
|-----------|---------|
| Arduino Uno R3 | Main Controller |
| MQ-2 Sensor | Smoke Detection |
| MQ-6 Sensor | LPG/Gas Detection |
| Active Buzzer | Alarm System |
| Breadboard | Circuit Prototyping |
| Jumper Wires | Component Connections |

# System Architecture
<img width="621" height="324" alt="image" src="https://github.com/user-attachments/assets/e9b149cd-1599-4fb8-bb99-1820508225a7" />

# Flow Diagram
<img width="579" height="666" alt="image" src="https://github.com/user-attachments/assets/d695bca1-1b3f-4344-8528-434ca47cb1a1" />

# Detection Logic
The system continuously reads analog values from both sensors:
- MQ-2 monitors smoke concentration.
- MQ-6 monitors LPG and combustible gas concentration.

# Alarm Conditions
| Condition | Action |
|-----------|----------|
| Gas Value ≥ 500 | Activates buzzer at 1000 Hz for 500 ms |
| Smoke Value ≥ 400 | Activates buzzer at 1200 Hz for 500 ms |

Different buzzer frequencies help distinguish between gas leak and smoke detection events.

# Technologies Used
- Arduino Uno
- Embedded C/C++
- MQ-2 Sensor
- MQ-6 Sensor
- Arduino IDE

# Results
The prototype successfully detected:
- LPG gas exposure
- Smoke presence
- Early-stage fire indicators

The buzzer responded immediately when sensor readings exceeded predefined thresholds, providing an effective early warning mechanism.

# Demonstration Video:
https://youtu.be/6OvZXrAInAo

# Authors
- Naufal Arya Pradipta 235150300111028
- Adhitya Noer Effendi 235150307111024
- Irham Dzaki Alfaruq 235150307111025

