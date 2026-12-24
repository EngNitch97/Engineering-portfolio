# Angular Position Control System

<p align="center">
  <img src="Images/prototype.jpg" alt="Completed angular position control rig" width="750"><br>
  <em>Figure 1 - Completed prototype with its mechanical assembly and control electronics.</em>
</p>

### DC Motor Control and Experimental Test Rig

**University of Ottawa - MCG3706**

Mechanical Design | Mechatronics | Feedback Control | Testing

**Tools:** SolidWorks, Arduino, Python and 3D printing.  
**Status:** Prototype built and bench-tested.

---

## Project Overview

Designed and built an electromechanical test rig combining a DC motor, rotating inertia bar and optical encoder.

The project covered CAD design, fabrication, assembly, feedback control and experimental evaluation.

## My Contribution

- Designed and 3D-printed the motor and encoder supports.
- Integrated the mechanical components, Arduino and motor-driver electronics.
- Contributed to controller tuning and bench testing.

## Mechanical Design

Custom supports aligned the motor, bar and encoder on a vertical axis. The base also supported the Arduino, breadboard and protractor for visual angle checks.

<p align="center">
  <img src="Images/mechanical-design.jpg" alt="SolidWorks model of the test rig" width="750"><br>
  <em>Figure 2 - SolidWorks design of the supporting structure and component interfaces.</em>
</p>

<p align="center">
  <img src="Images/mechanical-alignment.jpg" alt="Side view of the mechanical assembly" width="360">
  <img src="Images/electronics-integration.jpg" alt="Top view of the electronic integration" width="360"><br>
  <em>Figures 3 and 4 - Mechanical arrangement (left) and electronic integration (right).</em>
</p>

## Control and Data Acquisition

An Arduino Uno and L293D H-bridge controlled the motor using encoder feedback. P, PI, PD and PID settings were tested with a 20 ms control interval.

A Python interface configured the gains and setpoints, plotted the responses, and exported measurements to CSV and Excel.

<p align="center">
  <img src="Images/control-block-diagram.png" alt="Closed-loop position control architecture" width="750"><br>
  <em>Figure 5 - Feedback loop connecting the controller, motor, rotating bar and encoder.</em>
</p>

## Experimental Results

- **12 trials:** four controller configurations at 30°, 90° and 180°.
- **PI results:** stable settling at all three setpoints, with a reported maximum final error of approximately 0.35°.
- **Test scope:** one trial per configuration; repeatability was not established.

<details>
<summary>View response curves and model comparison</summary>

<p align="center">
  <img src="Images/response-30deg.jpg" alt="Measured responses at 30 degrees" width="750"><br>
  <em>Figure 6 - Comparison of P, PI, PD and PID responses at 30°.</em>
</p>

<p align="center">
  <img src="Images/response-90deg.jpg" alt="Measured responses at 90 degrees" width="750"><br>
  <em>Figure 7 - Comparison of P, PI, PD and PID responses at 90°.</em>
</p>

<p align="center">
  <img src="Images/response-180deg.jpg" alt="Measured responses at 180 degrees" width="750"><br>
  <em>Figure 8 - Comparison of P, PI, PD and PID responses at 180°.</em>
</p>

<p align="center">
  <img src="Images/model-comparison.png" alt="Measured responses compared with theoretical models" width="750"><br>
  <em>Figure 9 - Experimental measurements compared with linear and identified models.</em>
</p>

</details>

## Engineering Takeaways

Testing highlighted the effects of shaft alignment, friction, PWM limits and encoder quantization on the position response.

---

[Back to Engineering Projects](../README.md) | [Back to Main Portfolio](../../README.md)
