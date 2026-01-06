# Project-Sentinel

# AegisDrive
## Dual-Core Safety-Critical Unmanned Ground Vehicle (UGV) Platform

**Codename:** Project Sentinel  
**Chassis Reference:** Project Chimera – Chassis Rev. A  
**Status:** Academic Submission / Technical Prototype  
**License:** MIT Open Source

---

This document serves as the complete technical report for **AegisDrive**, describing the mechanical, electrical, embedded, control, safety, and operational design of the platform.

## 📖 Table of Contents
1. [Introduction](#1-introduction)
2. [Problem Definition & Objectives](#2-problem-definition--objectives)
3. [System Requirements](#3-system-requirements)
4. [Design Philosophy](#4-design-philosophy)
5. [Overall System Architecture](#5-overall-system-architecture)
6. [Chassis Design Overview](#6-chassis-design-overview)
7. [Detailed Chassis Geometry & Dimensions](#7-detailed-chassis-geometry--dimensions)
8. [Material Selection & Manufacturing](#8-material-selection--manufacturing)
9. [Mechanical Strength & Stability Analysis](#9-mechanical-strength--stability-analysis)
10. [Component Zoning & Layout](#10-component-zoning--layout)
11. [Power System Design](#11-power-system-design)
12. [Motor & Drive System](#12-motor--drive-system)
13. [Embedded Control Architecture](#13-embedded-control-architecture)
14. [STM32 Safety Controller Design](#14-stm32-safety-controller-design)
15. [ESP32 High-Level Controller Design](#15-esp32-high-level-controller-design)
16. [Communication Architecture](#16-communication-architecture)
17. [Operational Modes](#17-operational-modes)
18. [State Machine Logic](#18-state-machine-logic)
19. [Signal Quality & Telemetry System](#19-signal-quality--telemetry-system)
20. [Operator Interface Design](#20-operator-interface-design)
21. [Safety & Failsafe Mechanisms](#21-safety--failsafe-mechanisms)
22. [Emergency Stop System](#22-emergency-stop-system)
23. [Testing & Validation Methodology](#23-testing--validation-methodology)
24. [Risk Analysis & Mitigation](#24-risk-analysis--mitigation)
25. [Ethical & Responsible Use](#25-ethical--responsible-use)
26. [Maintenance & Serviceability](#26-maintenance--serviceability)
27. [Performance Expectations](#27-performance-expectations)
28. [Future Enhancements](#28-future-enhancements)
29. [Limitations](#29-limitations)
30. [Bill of Materials (BOM)](#30-detailed-bill-of-materials-bom)

---

### 1. Introduction
The AegisDrive platform is engineered with a strong emphasis on safety, modularity, and deterministic behavior. Unlike hobby-grade RC vehicles, this platform utilizes professional systems engineering practices to create a robust Unmanned Ground Vehicle (UGV) suitable for research and development.

### 2. Problem Definition & Objectives
Standard remote-control vehicles lack the redundancy and failsafe mechanisms required for autonomous or semi-autonomous operation in populated environments. 
* **Objective:** To design a UGV where safety is the primary constraint.
* **Goal:** Implement a split-architecture design separating high-level logic from low-level actuation.

### 3. System Requirements
* **Latency:** Control loop latency must be < 50ms.
* **Failsafe:** Loss of signal must trigger an immediate motor stop within 500ms.
* **Runtime:** Minimum 20 minutes of continuous operation.
* **Telemetry:** Real-time reporting of voltage, current, and RSSI.

### 4. Design Philosophy
The core philosophy is **"Deterministic Safety."** Every state transition (e.g., from Idle to Run) must be explicit and reversible. The system rejects "undefined behavior" by utilizing strict Finite State Machines (FSM) on both controller nodes.

### 5. Overall System Architecture
The system uses a **Dual-Core Architecture**:
1.  **ESP32:** Handles WiFi/BLE, Telemetry, and User Interface.
2.  **STM32:** Handles PWM generation, Sensor Fusion, and Safety Interrupts.


### 6. Chassis Design Overview
**Reference:** Project Chimera – Rev. A.  
The chassis is a custom-designed platform focusing on low center-of-gravity (CG) and modular mounting points for sensors.

### 7. Detailed Chassis Geometry & Dimensions
* **Wheelbase:** Optimized for stability at speed.
* **Track Width:** Wide enough to prevent rollover during high-speed cornering.
* **Clearance:** Sufficient for mild off-road terrain.

### 8. Material Selection & Manufacturing
* **Primary Material:** High-grade Plywood (Prototyping Phase) / Aluminum Composites (Target).
* **Rationale:** Wood offers excellent vibration damping and ease of modification during the R&D phase.

### 9. Mechanical Strength & Stability Analysis
The chassis is designed to withstand the torque loads of the high-current DC gear motor. Stress analysis focuses on the motor mount points and the steering servo brackets to ensure zero flex under load.

### 10. Component Zoning & Layout
To minimize Electromagnetic Interference (EMI):
* **Zone A (Noisy):** Motors, ESC, 12V Buck Converter.
* **Zone B (Quiet):** STM32, ESP32, Receiver, Sensors.
* **Separation:** These zones are physically separated by at least 50mm.

### 11. Power System Design
The power system is split into two isolated rails:
* **Logic Rail (5V):** Powers MCUs and Sensors (via Buck Converter).
* **Drive Rail (12V):** Powers Motors and Servos (via separate Buck Converter).


### 12. Motor & Drive System
* **Propulsion:** 1x High-Torque Metal Gear DC Motor.
* **Steering:** 4x High-Torque Servos allowing for precise Ackerman or Crab steering geometry.
* **Driver:** High-Current Electronic Speed Controller (ESC).

### 13. Embedded Control Architecture
The firmware operates on a master-slave principle where the ESP32 (Master) requests state changes, but the STM32 (Slave) has the final authority to grant or deny them based on safety sensors.

### 14. STM32 Safety Controller Design
The **STM32F103C8T6** runs a bare-metal C++ firmware.
* **Role:** Hard Real-Time control.
* **Features:** Hardware Timer Interrupts for PWM, ADC DMA for sensor reading.


### 15. ESP32 High-Level Controller Design
The **ESP32** runs FreeRTOS.
* **Role:** Soft Real-Time logic.
* **Features:** WiFi telemetry server, OLED display driver, remote input parsing.

### 16. Communication Architecture
* **Link:** NRF24L01+ (2.4GHz).
* **Protocol:** Custom packet structure with Checksum and Acknowledgment (ACK).
* **Inter-Chip:** UART/SPI bridge between STM32 and ESP32.


### 17. Operational Modes
1.  **IDLE:** Motors Disarmed, Telemetry Active.
2.  **ARMED:** High Voltage Rail Active, Brakes Engaged.
3.  **RUN:** Active Driving.
4.  **CALIBRATION:** Sensor zeroing (gyros/steering).

### 18. State Machine Logic
The system enforces a strict flow:
`INIT -> CHECK -> IDLE <-> ARMED <-> RUN`
Any error (signal loss, voltage drop) forces a transition to `SAFE_STOP`.

### 19. Signal Quality & Telemetry System
The dashboard displays:
* **RSSI (dbm):** Signal strength.
* **Packet Loss (%):** Connection health.
* **Battery Voltage (V):** Remaining power.

### 20. Operator Interface Design
* **Visual:** 0.96" OLED Display on the vehicle.
* **Audible:** Active Buzzer for startup, arming, and error codes.
* **Remote:** NRF24L01 handheld transmitter (Titan Remote).

### 21. Safety & Failsafe Mechanisms
* **Heartbeat Monitor:** If the STM32 does not receive a valid packet from the ESP32 every 100ms, it kills motor power.
* **Brownout Protection:** System resets to SAFE mode if voltage drops below 13.5V.

### 22. Emergency Stop System
A physical **Latching E-Stop Button** is wired in series with the main actuator power. Pressing this physically cuts power to the ESC, regardless of software state.


### 23. Testing & Validation Methodology
* **Unit Testing:** Validating individual sensors and servos.
* **Integration Testing:** Bench testing the full electrical system.
* **Field Testing:** Controlled run in an open environment to tune PID loops.

### 24. Risk Analysis & Mitigation
* **Risk:** Runaway vehicle.
* **Mitigation:** Default state of ESC is "Neutral". Logic requires specific "Arming Sequence" (up-down-center) to enable motors.

### 25. Ethical & Responsible Use
This platform is intended for educational and research purposes only. It complies with local radio frequency regulations regarding the 2.4GHz ISM band.

### 26. Maintenance & Serviceability
The chassis features a "clam-shell" or "open-deck" design, allowing easy access to the battery compartment and electronics bay for field repairs.

### 27. Performance Expectations
* **Speed:** Approx. 15-20 km/h (Geared for torque).
* **Range:** ~300 meters (Line of Sight).
* **Uptime:** 20-30 minutes per battery charge.

### 28. Future Enhancements
* Integration of LIDAR for SLAM.
* Migration to a custom PCB to replace wiring harnesses.
* Camera integration for FPV (First Person View) driving.

### 29. Limitations
* **Weather:** Not water-resistant (IP20 rating).
* **Payload:** Limited by the suspension-less design of the Chimera chassis.

---

### 30. DETAILED BILL OF MATERIALS (BOM)

| S.No | Component Name | Specification | Qty | Cost (INR) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **ESP32 / ESP8266** | WiFi/BLE MCU (Primary Control) | 1 | ₹600 |
| 2 | **STM32F103C8T6** | ARM Cortex-M3 Safety Controller | 1 | ₹450 |
| 3 | **ESC** | High-current motor controller | 1 | ₹700 |
| 4 | **DC Gear Motor** | High-torque metal gear motor | 1 | ₹900 |
| 5 | **4S LiPo Battery** | 14.8V rechargeable pack | 1 | ₹2,100 |
| 6 | **Buck Converter (5V)** | Logic supply regulator | 1 | ₹200 |
| 7 | **Buck Converter (12V)** | Motor/actuator supply | 1 | ₹250 |
| 8 | **E-Stop Switch** | Latching hardware E-STOP | 1 | ₹300 |
| 9 | **OLED / TFT Display**| Telemetry & UI display | 1 | ₹400 |
| 10 | **NRF24L01 Module** | 2.4GHz wireless transceiver | 2 | ₹400 |
| 11 | **Servo Motors** | High-torque steering servos | 4 | ₹1,200 |
| 12 | **Wheels** | High-grip wheels | 2 | ₹500 |
| 13 | **Chassis Material** | Wood / Plywood | 1 | ₹400 |
| 14 | **Fasteners** | Screws, bolts, standoffs | Set | ₹300 |
| 15 | **Wiring** | Power & signal wiring | Set | ₹250 |
| 16 | **Sensors** | Voltage & Current sensors | 1 | ₹300 |
| 17 | **Buzzer** | Audible warning indicator | 1 | ₹100 |
| 18 | **Status LEDs** | Visual status indicators | Set | ₹100 |
| 19 | **Electronic Clutch** | Motor power isolation | 1 | ₹600 |
| 20 | **Tools** | Soldering iron, consumables | — | ₹2,000 |
| **Total**| **Estimated Cost** | | | **~₹9,500** |

---
*Created for Academic Review 2026*
