
# ESP32-Based Wireless Robotic Arm Control System

## Overview

An embedded robotic arm control system developed at NYU Tandon School of Engineering. The system enables wireless browser-based servo control and Cartesian positioning using an ESP32 microcontroller.

## Features

- Wireless communication through ESP32 SoftAP
- Browser-based control of six servo motors
- Independent servo angle adjustment
- Forward and inverse kinematics
- XYZ coordinate and end-effector pitch control
- Joint-limit validation
- Unreachable target detection

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | ESP32 DEVKIT V1 |
| Servo Motors | 6 |
| PWM Frequency | 50 Hz |
| PWM Resolution | 16-bit |
| UART Baud Rate | 9,600 bps |
| UART Packet Size | 25 bytes |
| Servo Command Range | 0–180 degrees |

## System Architecture

Browser Interface → Wi-Fi / HTTP → ESP32 → Motor Controller → Robotic Arm

## Technologies

- Embedded C++
- Arduino IDE
- ESP32
- Wi-Fi and HTTP
- UART Communication
- Pulse Width Modulation (PWM)
- Forward and Inverse Kinematics

## Results

The system successfully demonstrated independent control of all six servo motors and physical robotic arm movement using Cartesian coordinate inputs.

## Demonstration

[Watch the demonstration video] [here](https://github.com/thopicul/esp32-robotic-arm-controller/blob/e24081110cab060a650b285b2801f8ff340c425e/videos/servo_control.md)

## Project Context

Developed as a team project at NYU Tandon School of Engineering during Fall 2026.

Source code is maintained in a private repository due to academic coursework and team collaboration considerations.
