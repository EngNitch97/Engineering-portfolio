# Intelligent Medication Dispenser

<p align="center">
  <img src="Images/prototype.jpg" alt="Completed intelligent medication dispenser prototype" width="750">
</p>

<p align="center">
  <em>Figure 1 - Completed prototype with three cartridges, a weighing tray, and acceptance and rejection bins.</em>
</p>

### Automated Dispensing with Optical Counting and Mass Verification

**University of Ottawa — ELG3336**

Mechanical Design | Electronics | Mechatronics | Prototyping

---

## Project Overview

The Intelligent Medication Dispenser is an automated electromechanical system designed to dispense requested quantities from three independent cartridges.

The system combines rotary dispensing mechanisms, infrared counting sensors, and a load cell to verify the collected dose before release.

An Arduino Mega 2560 coordinates dispensing, processes sensor measurements, and controls a servo-operated tray that directs samples toward an acceptance or rejection bin.

The prototype was designed, fabricated, assembled, and tested using dummy tablets.

---

## Engineering Objectives

- Develop a modular three-cartridge dispensing mechanism.
- Control each cartridge independently.
- Count released samples using infrared sensors.
- Compare the collected mass with the expected dose mass.
- Automate acceptance and rejection sorting.
- Integrate mechanical components, electronics, and embedded control.

---

## Mechanical Architecture

The mechanical architecture includes:

- Three cylindrical storage cartridges.
- Single-pocket rotary dispensing disks.
- Individual stepper motors and mounting interfaces.
- Infrared sensor brackets at each outlet.
- A common collection funnel.
- A central weighing and tilting tray.
- A supporting frame.
- Separate acceptance and rejection bins.

The assembly was developed in SolidWorks to integrate the dispensing mechanisms, sensors, and weighing system.

Each rotary disk is approximately 75 mm in diameter. A double-plate tray accommodates the load cell while preserving the pivot required for sorting.

<p align="center">
  <img src="Images/mechanical-design.jpg" alt="SolidWorks assembly, rotary disk, and tilting tray" width="750">
</p>

<p align="center">
  <em>Figure 2 - SolidWorks model showing the complete assembly, dispensing disk, and double-plate tray.</em>
</p>

---

## Electronics and Control System

The electronic system integrates:

- Arduino Mega 2560 controller.
- Three 28BYJ-48 stepper motors.
- Three ULN2003 motor drivers.
- Three infrared break-beam sensors.
- A strain-gauge load cell with an HX711 amplifier and ADC.
- An MG90S servo for tray positioning.
- An LCD1602 display.
- An external regulated 5 V peripheral supply.

The optical sensors provide independent passage counts for each cartridge. The load cell provides a separate measurement of the collected dose.

The controller combines these measurements to determine whether the dose meets the programmed verification conditions.

<p align="center">
  <img src="Images/system-architecture.png" alt="Electronic architecture of the dispenser" width="750">
</p>

<p align="center">
  <em>Figure 3 - Functional architecture connecting the sensors, controller, motor drivers, sorting servo, and display.</em>
</p>

---

## Operating Sequence

1. Enter the requested quantity for each cartridge through the Serial Monitor.
2. Operate the cartridges sequentially.
3. Stop each dispensing mechanism when its optical count reaches the target.
4. Measure the collected mass on the stationary tray.
5. Compare the optical counts and mass with the requested dose.
6. Direct the verified dose toward the appropriate collection bin.
7. Check the tray before starting another cycle.

Acceptance requires matching counts, no detected fault, and a mass error within the programmed tolerance.

Unavailable mass readings, blocked sensors, or dispensing timeouts require inspection.

---

## Fabrication and Assembly

Custom structural components and sensor mounts were produced through 3D printing.

The motors, dispensing disks, optical sensors, weighing tray, and electronics were assembled into the frame. Individual subsystems were tested before full integration.

<p align="center">
  <img src="Images/fabrication-assembly.jpg" alt="Motor mounting and mechanical and electronic assembly" width="750">
</p>

<p align="center">
  <em>Figure 4 - Fabrication and assembly of the motor mounts, sensor interfaces, frame, and electronics.</em>
</p>

### Design Improvements

- Introduced an external power supply after the Arduino power connection proved insufficient for the actuators.
- Replaced slow sensor polling with hardware interrupts to capture short optical events.
- Implemented gradual servo movement to reduce sample scattering during sorting.

---

## Experimental Testing

### Sample Mass Characterization

Thirty individual dummy tablets were measured, with ten samples from each cartridge.

The pooled mean mass was 1.0205 g. A rounded reference of 1.02 g per sample was used in the firmware to calculate the expected dose mass.

An initial acceptance tolerance of ±0.50 g was implemented.

<p align="center">
  <img src="Images/sample-mass-results.png" alt="Measured masses of thirty dummy tablets" width="750">
</p>

<p align="center">
  <em>Figure 5 - Measured sample masses for cartridges A, B, and C, compared with the firmware reference.</em>
</p>

### Acceptance and Rejection Demonstrations

An accepted cycle was documented with optical verification PASS, mass verification PASS, and an ACCEPT decision.

A separate rejection trial produced the following results:

| Parameter | Recorded Result |
| --- | --- |
| Requested quantities A / B / C | 2 / 2 / 2 |
| Optical counts A / B / C | 2 / 2 / 2 |
| Expected mass | 6.120 g |
| Measured mass | 0.848 g |
| Absolute mass error | 5.272 g |
| Final decision | REJECT |

The rejection record also reported an unstable scale. The underlying cause was not isolated.

These demonstrations verified the implemented decision sequence but did not establish a statistical reliability rate.

---

## Technical Skills

| Category | Skills |
| --- | --- |
| CAD | SolidWorks parts and assemblies |
| Mechanical Design | Rotary mechanisms, mounting interfaces, tilting tray |
| Electronics | Sensors, motor drivers, signal conditioning |
| Embedded Control | Arduino programming, event counting, sequence control |
| Manufacturing | 3D printing and mechanical assembly |
| Testing | Load-cell calibration, subsystem testing, experimental evaluation |

---

## Project Status

**Completed academic project — functional prototype built and tested.**

The documented scope covers mechanical design, fabrication, electronic integration, programming, and bench testing with dummy tablets.

The prototype assumes correctly loaded cartridges and does not independently identify medication or establish clinical safety.

---

## Engineering Relevance

This project demonstrates the integration of mechanical design, electronics, manufacturing, and experimental testing in an automated physical system.

The experience is relevant to mechanical product development, mechatronics, automated equipment, and prototype validation.

---
## Demonstration Video

<p align="center">
  <a href="https://youtu.be/ls8hQnD8rWU">
    <img src="https://img.youtube.com/vi/ls8hQnD8rWU/hqdefault.jpg" alt="Watch the Intelligent Medication Dispenser demonstration" width="650">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/ls8hQnD8rWU">▶ Watch the demonstration on YouTube</a>
</p>

[Back to Engineering Projects](../README.md)

[Back to Main Portfolio](../../README.md)
