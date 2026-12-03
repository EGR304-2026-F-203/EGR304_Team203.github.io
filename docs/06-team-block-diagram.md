---
title: Team Block Diagram
---


## Introduction

The team block diagram shows how each team member's part of the project connects and works together. It shows the main components, microcontrollers, connector pin assignments, and the analog and digital signals used between each board.

## System Overview

The project is split into four main parts, with each team member responsible for a different part of the system:

* **Stellan:** Speaker
* **Jojo:** Microphone
* **Ramon:** Motor and Pressure Sensor

### Connector Pin Assignments

**Jojo and Stellan Connector**

| **Pin** | **From** | **To** | **Type**        | **Description**       |
| :-----: | :-----: | :----: | :-------------- | :-------------------- |
|    1    |    -    |   -    | -               | Not used              |
|    2    |    -    |   -    | -               | Not used              |
|    3    | Jojo (?) | Stellan (RC3) | 0V / 5V Digital | Audio is 1–100        |
|    4    | Stellan (RC3) | Jojo (?) | 0V / 5V Digital | Microphone ON/OFF     |
|    5    |    -    |   -    | -               | Not used              |
|    6    |    -    |   -    | -               | Not used              |
|    7    |    -    |   -    | -               | Not used              |
|    8    | Ground | Ground | Ground          | Ground                |

**Ramon and Stellan Connector**

| **Pin** | **From** | **To** | **Type**        | **Description**       |
| :-----: | :-----: | :----: | :-------------- | :-------------------- |
|    1    |    -    |   -    | -               | Not used              |
|    2    |    -    |   -    | -               | Not used              |
|    3    | Ramon (?) | Stellan (RF1) | 0V / 5V Digital | Pressure is 1–100     |
|    4    | Stellan (RF0) | Ramon (?) | 0V / 5V Digital | Motor ON/OFF          |
|    5    |    -    |   -    | -               | Not used              |
|    6    |    -    |   -    | -               | Not used              |
|    7    |    -    |   -    | -               | Not used              |
|    8    | Ground | Ground | Ground          | Ground                |

## Images

![Block Diagram](image/Team203Diagram.drawio.png)

**Figure 1:** Team Block Diagram

[Block Diagram](https://github.com/EGR304-2026-F-203/EGR304_Team203.github.io/blob/main/docs/Appendix/Team203Diagram.drawio.xml)

## Results

The team block diagram shows how the four boards connect through the ribbon cable connectors. Each board uses a PIC18F57Q43 Curiosity Nano to control its part of the system. The diagram also shows the pin assignments and the analog and digital signals used between the boards.

## Board Message Structure

The team decided on using a text-based message structure, with both the microphone (Jojo) and motor/pressure sensor (Ramon) boards sending a value between 0-100 to the central speaker board (Stellan). The central board will then utilize that information to determine what sounds the speaker should make, and will also send a text ON or OFF signal back to the motor board. This structure was decided upon due to both ease-of-implementation and effectiveness.

## Conclusions and Future Work

The block diagram gives the team a clear layout for how each part of the system will connect and communicate. As the project continues, the diagram can be updated if components, pin assignments, or connections change.

## External Links

[Team Block Diagram Link](https://idealab.asu.edu)

## References

Arizona State University, EGR 304. "Team Block Diagram." Embedded Systems Design.
