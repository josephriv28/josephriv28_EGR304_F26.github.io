---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview

This block diagram illustrates the individual subsystem responsible for user input and inter-board interaction for the RadioLink system. It shows how the major components are connected, how power is distributed, and how signals travel between the subsystem and the rest of the team's device.

The subsystem receives power from an independent 9V, 3A DC power supply, which is regulated to 5V through an LM7805 voltage regulator. This provides power to the PIC18F57Q43 Curiosity Nano and its associated button and LED circuitry. Each subsystem has its own voltage regulator while sharing a common ground with the other boards.

The PIC18F57Q43 serves as the primary controller. Due to problems encountered with the temperature sensor and operational amplifier before the final demonstration, these components were excluded from the final functionality. Instead, the design focuses on user input and interaction between the four subsystems. A dedicated communication button allows the boards to interact through the coordination connector, while also providing a way to test the red LED and verify the microcontroller's response.

These components support the team's product requirements by providing physical user controls, visual feedback, and connections between the individual boards. The dedicated button also supports the goal of an intuitive interface that does not require a separate smartphone or computer. The independent power arrangement allows each subsystem to operate without depending on another board for its power.

## Individual Block Diagram 


![Final Individual Block Diagram](Final%20Individual%20Block%20Diagram.drawio.png)

