# Embedded-Multi-Motor-Control-System-with-80C54-Microcontroller
This project presents a motor control board designed using the 80C54 microcontroller and dual L298 motor driver ICs in Proteus. The system is capable of controlling multiple DC motors through efficient signal processing and driver interfacing.

## Project files

- [Proteus simulation](Motor%20Board%20Design.pdsprj) contains the motor-board design.
- [Microcontroller source](Microcontroller%20Code.cpp) defines the four motor channels and movement sequence.
- [Design report and bill of materials](MOTOR%20BOARD%20DESIGN%20%28%20Report%20%26%20BOM%20%29.docx) records the design and component list.

In the firmware, the demonstration moves forward, stops, reverses, stops, turns right, stops, and turns left before repeating. The source uses the 8051-family `reg51.h` header and `sbit` declarations.
