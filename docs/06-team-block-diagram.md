---
title: Team Block Diagram
---


## Introduction

The team block diagram shows how each team member's part of the project connects and works together. It shows the main components, microcontrollers, connector pin assignments, and the analog and digital signals used between each board.

## System Overview

The system uses a hub-and-spoke communication architecture, with Stellan's speaker subsystem serving as the central control hub. Both the microphone and pressure sensor subsystems successfully transmitted sensor information to the central hub. Motor control was part of the original system design but was not successfully implemented in the final prototype.

* **Stellan Smith-Rel:** Speaker and Central Control
* **Joseph White:** Microphone and Sound Detection
* **Ramon Duarte:** Motor Control and Pressure Sensor

### Connector Pin Assignments

**Jojo and Stellan Connector**

| **Pin** | **From** | **To** | **Type** | **Description** |
| :---: | :--- | :--- | :--- | :--- |
| 1 | - | - | - | Not used for inter-board communication |
| 2 | - | - | - | Not used for inter-board communication |
| 3 | Joseph (RC6 TX) | Stellan (RC3 RX) | UART Digital | Relative sound level, 1–100 |
| 4 | Stellan (RC2 TX) | Joseph (RC7 RX) | UART Digital | Receive connection; not required by final microphone firmware |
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
| 4 | Stellan (RF0 TX) | Not connected | UART Digital | Intended motor control output; no receiving connection on Ramon's final schematic |
| 5 | - | - | - | Not used |
| 6 | - | - | - | Not used |
| 7 | - | - | - | Not used |
| 8 | Ground | Ground | Ground | Common signal reference |

## Team Block Diagram

![Block Diagram](image/Team203Diagram.drawio.png)

**Figure 1:** Team Block Diagram

[Block Diagram](https://github.com/EGR304-2026-F-203/EGR304_Team203.github.io/blob/main/docs/Appendix/Team203Diagram.drawio.xml)

## Results
The three PCBs were manufactured, assembled, programmed, and interconnected during final system testing. Both the microphone and pressure sensor subsystems successfully communicated with the central control subsystem. Pressure sensor information was successfully received and displayed through Stellan's PuTTY serial terminal.

Motor operation was not successfully demonstrated in the final prototype. This limitation was considered acceptable by the instructor because the team consisted of three members rather than four. Completing motor functionality remains an objective for Version 2.0.

## Board Message Structure

The original communication plan proposed a text-based message structure. During firmware development, the microphone subsystem implemented a single-byte numeric message to simplify communication with the central control subsystem.

| Source | Destination | Message Content | Purpose | Status |
|---|---|---|---|---|
| Microphone | Central Control | Numeric value from 1 to 100 | Communicate relative sound level | Verified |
| Pressure Sensor | Central Control | Pressure sensor information | Communicate physical interaction | Verified through PuTTY |
| Central Control | Motor | Intended ON/OFF command | Control motor operation | Not successfully implemented |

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

The central control subsystem successfully received information from both the microphone and pressure sensor subsystems. Motor control remained incomplete in the final prototype.

## Top Five Software Design Changes

| Change | Description | Benefit |
|---|---|---|
| 1. Centralized system control | Established the speaker subsystem as the central communication and control hub. | Simplified coordination between the three subsystems. |
| 2. Digital microphone processing | Implemented ADC sampling and peak-to-peak amplitude calculations. | Allowed the microphone subsystem to quantify relative sound intensity. |
| 3. Sound level normalization | Converted microphone amplitude measurements into a range of 1 to 100. | Provided a consistent range for central control decisions. |
| 4. Numeric UART messaging | Implemented single-byte numeric transmission for microphone data instead of text-based messages. | Reduced communication overhead and simplified data processing. |
| 5. Subsystem integration | Established communication between both sensor subsystems and the central control subsystem. | Demonstrated successful communication between all three independently developed PCBs. |

## Conclusions and Future Work

The team block diagram provided a foundation for subsystem development, connector assignments, and communication planning.

The final electronic prototype demonstrated the integration of three independently developed custom PCBs using a centralized communication architecture. Both microphone and pressure sensor communication were successfully verified. Motor operation remained incomplete at the conclusion of the project.

Future improvements should include completing motor control functionality, standardized message formats, communication error detection, communication timeout handling, and additional system-level testing.

The block diagram should also be maintained as hardware connections and firmware configurations are revised in future product versions.

## References

Arizona State University, EGR 304. "Team Block Diagram." Embedded Systems Design.
