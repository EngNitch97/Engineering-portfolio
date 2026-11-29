# RhythmClaw

<p align="center">
  <img src="Images/prototype.png" alt="Finished RhythmClaw prototype" width="750">
</p>

<p align="center">
  <em>Figure 1 - Finished prototype: three articulated robotic fingers housed in a printed mechanical assembly.</em>
</p>

### Assistive Robotic Hand for Piano Interaction

**University of Ottawa - GNG2501 | Team Project | 2025**

Mechanical Design | Assistive Robotics | 3D Printing | Electronics Integration

**Status: Prototype built and tested**

[▶ Watch the demonstration](https://youtu.be/_KvO8To6SQM) | [Back to Main Portfolio](../../README.md)

---

## Project Overview

RhythmClaw is a robotic hand developed to support piano interaction for people with limited fine motor control. Our team designed, manufactured, assembled and tested a prototype combining printed mechanical components, six servomotors, Arduino control and a Python graphical interface.

## My Contribution

- Designed the robotic fingers and their mechanical interfaces.
- Integrated the finger mechanisms into the overall assembly.
- Assembled the physical prototype.
- Supported electronics integration alongside my teammates.

The interface software and other subsystems were developed collaboratively by the project team.

## How It Works

The computer interface sends note commands to the Arduino over USB. A PWM servo driver controls two actuators per finger: one positions the finger horizontally, while the other presses and releases the selected piano key.

## Mechanical Design

### Robotic Finger

<p align="center">
  <img src="Images/finger-design.png" alt="Robotic finger drawing" width="750">
</p>

<p align="center">
  <em>Figure 2 - Finger drawing showing the curved geometry, actuator interface, section views and principal dimensions.</em>
</p>

### Housing and Mounting Features

<p align="center">
  <img src="Images/housing-cad.png" alt="Upper and lower housing CAD views" width="750">
</p>

<p align="center">
  <em>Figure 3 - Team CAD views showing the housing sections and internal supports used to position the finger mechanisms.</em>
</p>

## Electronics Integration

<p align="center">
  <img src="Images/control-hardware.png" alt="Arduino servo driver and servomotors" width="750">
</p>

<p align="center">
  <em>Figure 4 - Hardware integration with the Arduino, PWM servo driver and connected servomotors.</em>
</p>

<p align="center">
  <img src="Images/conceptual-circuit.png" alt="Conceptual circuit illustration from the manual" width="750">
</p>

<p align="center">
  <em>Figure 5 - Conceptual wiring illustration reproduced from the manual. It shows a simplified four-servo arrangement; the final prototype used six servomotors and a PWM driver.</em>
</p>

## User Interface

<p align="center">
  <img src="Images/interface-overview.png" alt="Overview of the computer interface" width="750">
</p>

<p align="center">
  <em>Figure 6 - Interface overview with serial connection settings, note controls, custom commands and sequence playback.</em>
</p>

<p align="center">
  <img src="Images/note-control-interface.png" alt="Nine-note control interface" width="750">
</p>

<p align="center">
  <em>Figure 7 - Virtual piano interface grouping notes by finger and providing the serial-port connection control.</em>
</p>

<p align="center">
  <img src="Images/sheet-playback.png" alt="Custom note sequence entry" width="750">
</p>

<p align="center">
  <em>Figure 8 - The Your Sheet panel allows the user to enter a sequence and start playback with Play Sheet.</em>
</p>

## Fabrication and Assembly

The mechanical components were printed in PLA. The images below document actuator installation, enclosure assembly, wiring and system connection.

### Finger actuator installation

<p align="center">
  <img src="Images/assembly-01.png" alt="Finger actuator installation" width="750">
</p>

<p align="center">
  <em>Figure 9 - First servomotor fitted into the printed finger mechanism.</em>
</p>

### Enclosed finger mechanism

<p align="center">
  <img src="Images/assembly-02.png" alt="Enclosed finger mechanism" width="750">
</p>

<p align="center">
  <em>Figure 10 - Printed cover enclosing the finger actuator and supporting its connection.</em>
</p>

### Second actuator installation

<p align="center">
  <img src="Images/assembly-03.png" alt="Second actuator installation" width="750">
</p>

<p align="center">
  <em>Figure 11 - Second servomotor installed to provide the other axis of finger movement.</em>
</p>

### Arduino mounted in its enclosure

<p align="center">
  <img src="Images/assembly-04.png" alt="Arduino mounted in its enclosure" width="750">
</p>

<p align="center">
  <em>Figure 12 - Arduino positioned in the lower enclosure with connection leads accessible.</em>
</p>

### Closed Arduino enclosure

<p align="center">
  <img src="Images/assembly-05.png" alt="Closed Arduino enclosure" width="750">
</p>

<p align="center">
  <em>Figure 13 - Enclosure cover fitted around the controller with wiring routed through the openings.</em>
</p>

### External battery pack

<p align="center">
  <img src="Images/assembly-06a.png" alt="External battery pack" width="750">
</p>

<p align="center">
  <em>Figure 14 - Battery holder used to supply the servo actuation system.</em>
</p>

### Wiring extensions

<p align="center">
  <img src="Images/assembly-06b.png" alt="Wiring extensions" width="750">
</p>

<p align="center">
  <em>Figure 15 - Extended leads linking the controller and external supply to the main assembly.</em>
</p>

### Controller and driver wiring

<p align="center">
  <img src="Images/assembly-07.png" alt="Controller and driver wiring" width="750">
</p>

<p align="center">
  <em>Figure 16 - Close-up of the connections at the PWM servo driver during integration.</em>
</p>

### Driver connections

<p align="center">
  <img src="Images/assembly-08.png" alt="Driver connections" width="750">
</p>

<p align="center">
  <em>Figure 17 - Side view of the servo-driver board and attached wiring.</em>
</p>

### Servo channel connections

<p align="center">
  <img src="Images/assembly-09.png" alt="Servo channel connections" width="750">
</p>

<p align="center">
  <em>Figure 18 - Servo leads connected to the PWM driver inside the developing assembly.</em>
</p>

### Housing fasteners

<p align="center">
  <img src="Images/assembly-10.png" alt="Housing fasteners" width="750">
</p>

<p align="center">
  <em>Figure 19 - Fasteners securing the rear housing interface.</em>
</p>

### Wrist attachment interface

<p align="center">
  <img src="Images/assembly-11.png" alt="Wrist attachment interface" width="750">
</p>

<p align="center">
  <em>Figure 20 - Mounted wrist interface providing the mechanical connection to the robotic support.</em>
</p>

### Internal assembly before closure

<p align="center">
  <img src="Images/assembly-12a.png" alt="Internal assembly before closure" width="750">
</p>

<p align="center">
  <em>Figure 21 - Three finger mechanisms and internal wiring positioned before closing the housing.</em>
</p>

### Housing cover installation

<p align="center">
  <img src="Images/assembly-12b.png" alt="Housing cover installation" width="750">
</p>

<p align="center">
  <em>Figure 22 - Upper housing section being secured with a fastener.</em>
</p>

### USB connection

<p align="center">
  <img src="Images/assembly-13.png" alt="USB connection" width="750">
</p>

<p align="center">
  <em>Figure 23 - USB lead connected to the controller enclosure for communication with the computer.</em>
</p>

### Application connection

<p align="center">
  <img src="Images/note-control-interface.png" alt="Application connection" width="750">
</p>

<p align="center">
  <em>Figure 24 - The manual repeats this interface view for the final connection and application-startup step.</em>
</p>

## Testing and Design Iteration

The team checked printed-part fit, finger positioning, key actuation and communication between the interface and Arduino. Prototype iterations supported adjustments to geometry and finger angles.

Testing also identified the need for a separate servo supply when operating several actuators simultaneously.

## Tools and Technologies

| Area | Tools and methods |
| --- | --- |
| Mechanical design | SolidWorks, Onshape |
| Manufacturing | FDM 3D printing, PLA |
| Actuation | Six servomotors |
| Embedded control | Arduino IDE, PWM servo driver |
| Team software | Python, Tkinter, PySerial |
| Development | Assembly, iterative prototyping and physical testing |

## Engineering Outcomes

- Translated a user need into a physical assistive robotics prototype.
- Connected CAD design with fabrication and assembly.
- Integrated actuator mechanisms within a compact housing.
- Refined component fit and motion through prototype iterations.
- Produced assembly, operation and troubleshooting documentation as a team.

---

[Watch the demonstration](https://youtu.be/_KvO8To6SQM) | [Back to Main Portfolio](../../README.md)
