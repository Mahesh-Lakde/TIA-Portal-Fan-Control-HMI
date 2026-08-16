# Siemens TIA Portal Fan Control with HMI Animation

## Project Overview

This project is a PLC based Fan ON/OFF control system developed using Siemens TIA Portal.

The project includes PLC Ladder Logic programming and an HMI designed in WinCC. The HMI provides Start and Stop controls for the fan and displays an animated fan when the fan is running.

## Features

* Fan ON/OFF control using PLC
* Start and Stop buttons on HMI
* Ladder Logic programming
* Timer based fan animation
* Animated fan indication on HMI
* PLC output control
* HMI and PLC integration
* Simulation and testing

## Software Used

* Siemens TIA Portal
* WinCC HMI
* PLC Ladder Logic
* PLCSIM

## PLC Program

The PLC program contains three main networks.

### Network 1 - Fan ON/OFF Control

The Start command turns the fan ON and the Stop command turns the fan OFF.

The fan output is:

`%Q0.0`

Start memory bit:

`%M0.0`

Stop memory bit:

`%M0.1`

A self-holding arrangement is used to keep the fan ON after the Start command is activated.

### Network 2 - Timer

A TON timer is used to generate the timing required for the fan animation.

Timer:

`timer1`

The timer is activated when the fan output `%Q0.0` is ON.

### Network 3 - Fan Animation

The timer elapsed value is compared with a predefined value to generate an animation control bit.

Animation bit:

`%M0.3`

This bit is used to control the fan animation on the HMI.

## HMI Design

The HMI contains:

* Start button
* Stop button
* Animated fan
* Date and time display
* Siemens SIMATIC HMI interface

When the Start button is pressed, the fan output is activated and the fan animation is displayed.

When the Stop button is pressed, the fan output is turned OFF and the fan animation stops.

## Working Principle

1. The operator presses the **Start** button on the HMI.
2. The PLC receives the Start command.
3. The fan output `%Q0.0` turns ON.
4. The TON timer starts operating.
5. The timer generates the required timing signal.
6. The animation bit `%M0.3` controls the fan animation on the HMI.
7. When the **Stop** button is pressed, the fan output turns OFF.
8. The fan animation also stops.

