---
title: Team Block Diagram
---


## Introduction

The team block diagram shows how each team member's part of the project connects and works together. It shows the main components, microcontrollers, connector pin assignments, and the analog and digital signals used between each board.

## System Overview

The final system consists of three interconnected custom PCBs, with each team member responsible for a different electronic subsystem:

* **Stellan Smith-Rel:** Speaker and Central Control
* **Joseph White:** Microphone and Sound Detection
* **Ramon Duarte:** Motor Control and Pressure Sensor

The system uses a hub-and-spoke communication architecture, with Stellan's speaker subsystem serving as the central control hub. The microphone and pressure sensor subsystems provide sensor information to the central hub, which coordinates the speaker and motor outputs.

### Connector Pin Assignments

**Jojo and Stellan Connector**

| **Pin** | **From** | **To** | **Type** | **Description** |
| :---: | :--- | :--- | :--- | :--- |
| 1 | - | - | - | Not used for inter-board communication |
| 2 | - | - | - | Not used for inter-board communication |
| 3 | Joseph (RC6 TX) | Stellan (RX) | UART Digital | Relative sound level, 1–100 |
| 4 | Stellan (TX) | Joseph (RC7 RX) | UART Digital | Receive connection; not required by final microphone firmware |
| 5 | - | - | - | Not used for inter-board communication |
| 6 | - | - | - | Not used for inter-board communication |
| 7 | - | - | - | Not used for inter-board communication |
| 8 | Ground | Ground | Ground | Common signal reference |

**Ramon and Stellan Connector**

| **Pin** | **From** | **To** | **Type** | **Description** |
| :---: | :--- | :--- | :--- | :--- |
| 1 | - | - | - | Not used |
| 2 | - | - | - | Not used |
| 3 | Ramon (TX) | Stellan (RF1 RX) | UART Digital | Pressure sensor information |
| 4 | Stellan (RF0 TX) | Ramon (RX) | UART Digital | Motor ON/OFF command |
| 5 | - | - | - | Not used |
| 6 | - | - | - | Not used |
| 7 | - | - | - | Not used |
| 8 | Ground | Ground | Ground | Common signal reference |

## Team Block Diagram

![Block Diagram](image/Team203Diagram.drawio.png)

**Figure 1:** Team Block Diagram

[Block Diagram](https://github.com/EGR304-2026-F-203/EGR304_Team203.github.io/blob/main/docs/Appendix/Team203Diagram.drawio.xml)

## Results
The team block diagram illustrates how the three custom PCBs connect through ribbon cable connectors. Each subsystem uses a PIC18F57Q43 Curiosity Nano microcontroller to perform its assigned functions.

Analog signals are processed locally within the individual sensing subsystems, while digital communication is used to exchange information between the boards.

The three PCBs were manufactured, assembled, programmed, and interconnected during final system testing. The integrated prototype demonstrated communication between the subsystems and operation of the primary electronic functions.

## Board Message Structure

The original communication plan proposed a text-based message structure. During firmware development, the microphone subsystem implemented a single-byte numeric message to simplify communication with the central control subsystem.

| Source | Destination | Message Content | Purpose |
|---|---|---|---|
| Microphone | Central Control | Numeric value from 1 to 100 | Communicate relative sound level |
| Pressure Sensor | Central Control | Pressure sensor information | Communicate physical interaction |
| Central Control | Motor | ON/OFF command | Control motor operation |

### Microphone Communication Specifications

| Parameter | Configuration |
|---|---|
| Communication protocol | UART |
| Baud rate | 9600 bps |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Message size | 1 byte |
| Minimum sound level | 1 |
| Maximum sound level | 100 |
| Message format | Raw unsigned numeric value |

The microphone subsystem calculates the peak-to-peak amplitude of sampled audio signals and converts the result into a relative sound level between 1 and 100.

The resulting value is transmitted as a single numeric byte rather than an ASCII text string. This value represents relative sound intensity and is not a calibrated decibel measurement.

The central control subsystem receives sensor information and coordinates the speaker and motor functions.

## Top Five Software Design Changes

| Change | Description | Benefit |
|---|---|---|
| 1. Centralized system control | Established the speaker subsystem as the central communication and control hub. | Simplified coordination between the three subsystems. |
| 2. Digital microphone processing | Implemented ADC sampling and peak-to-peak amplitude calculations. | Allowed the microphone subsystem to quantify relative sound intensity. |
| 3. Sound level normalization | Converted microphone amplitude measurements into a range of 1 to 100. | Provided a consistent range for central control decisions. |
| 4. Numeric UART messaging | Implemented single-byte numeric transmission for microphone data instead of text-based messages. | Reduced communication overhead and simplified data processing. |
| 5. Subsystem integration | Integrated sensor information and motor control commands through the central control subsystem. | Allowed the individual electronic subsystems to operate together. |

## Conclusions and Future Work

The team block diagram provided a foundation for subsystem development, connector assignments, and communication planning.

The final electronic prototype demonstrated the integration of three independently developed custom PCBs using a centralized communication architecture.

Future improvements should include standardized message formats, communication error detection, communication timeout handling, and additional system-level testing.

The block diagram should also be maintained as hardware connections and firmware configurations are revised in future product versions.

## References

Arizona State University, EGR 304. "Team Block Diagram." Embedded Systems Design.
