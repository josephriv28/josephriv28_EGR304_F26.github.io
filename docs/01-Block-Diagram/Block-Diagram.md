---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview

This block diagram illustrates the individual subsystem responsible for user input and inter-board interaction for the RadioLink system. It demonstrates how the major components are connected, how power is distributed, and how signals travel between the subsystem and the rest of the team's device.

The subsystem receives power from an independent 9V, 3A DC power supply, which is regulated to 5V through an LM7805 linear voltage regulator. This regulated 5V supply provides power to the PIC18F57Q43 Curiosity Nano and the associated user interface circuitry, including the pushbutton and LED indicator. Each team member's subsystem incorporates its own voltage regulator, with a common ground shared between the subsystems to establish a common electrical reference.

The PIC18F57Q43 serves as the primary controller for the individual subsystem. Due to the issues that have occurred before the final demonstration, it was in the team's best interest to not utilize the temperature sensor or the operational amplifier, and to allow the final design to focus on user input and communication with the other subsystems. A dedicated pushbutton provides an input to the microcontroller, allowing the board to participate in the team's inter-subsystem interaction. The button also provides a means of testing the LED indicator, allowing the user to verify that the microcontroller is responding to the input.

Communication with the rest of the team occurs through the coordination connector, which provides the necessary digital I/O connections and a shared ground reference between the individual boards. This allows the subsystem to interact with the other boards while maintaining its own independent power regulation. Overall, the final design prioritizes reliable user input, LED functionality, and inter-board interaction rather than the temperature measurement functionality originally planned for the subsystem.

## Individual Block Diagram 


![Final Individual Block Diagram](Final%20Individual%20Block%20Diagram.drawio.png)

