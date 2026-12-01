# AR4 6-DOF robotic arm: build, wiring and encoder calibration

**IEEE RAS SMU team project.** Ahmed Ridha Melayah: mechanical assembly, electrical wiring, firmware
debugging and encoder calibration.

A 6-axis desktop robotic arm based on the open-source [Annin Robotics AR4](https://www.anninrobotics.com/):
closed-loop stepper motors with encoders on every joint, driven by a Teensy 4.1 and controlled from the
AR4 HMI on a PC.

<p align="center">
  <a href="docs/videos/ar4_demo.mp4"><img src="docs/videos/ar4_demo.gif" width="40%" alt="Demo video: the AR4 arm moving under HMI control (click for the full video)"></a>
</p>
<p align="center"><sub>Demo video: the assembled arm moving under HMI control (click for the full video).</sub></p>

<p align="center">
  <img src="docs/images/encoder_closed_loop_test.jpg" width="40%" alt="Closed-loop J2 encoder test reaching 90.09 degrees">
  <img src="docs/images/encoder_connector_wiring.jpg" width="40%" alt="Encoder cable re-terminated on its connector">
</p>

🎥 **Videos** (1, 2 and 3 axes running, angle calculation) are in the
[v1.0 release](https://github.com/Ridha2003/ar4-robotic-arm/releases/tag/v1.0).

## System

| block | parts |
|---|---|
| Controller | Teensy 4.1 running the AR4 firmware v3.0, serial link to the AR4 HMI on a PC |
| Actuation | 6 stepper motors with external drivers (step / direction), gear-head and belt reductions; e.g. J4 gear-head stepper 11HS20-0674D-PG14 and 17LS19-1684E-200G steppers |
| Feedback | quadrature encoder on every joint, limit switch per axis for homing and calibration |
| Cabling | GX16-4 aviation connectors, RJ45 and 9-pin connectors |
| Software | forward and inverse kinematics (modified DH parameters), joint and Cartesian jogging, taught programs |

## My work

**Mechanical.** Worked on the mechanical assembly of the arm and its joints.

**Electrical.** Wired the motors, drivers and encoders to the Teensy 4.1, including the encoder cables and
their connectors (photo above), and brought the axes up one at a time: 1, then 2, then 3 motors running
together (videos in the release).

**Firmware debugging and encoders.** Studied the AR4 Teensy firmware to understand how it generates
steps, reads the encoders and computes joint angles, and used that to solve the encoder problems:
- the joint angles derived from the encoder counts were wrong because of the counts-to-angle scaling;
- recalculated the conversion between encoder counts and joint angle (angle calculation video in the
  release);
- wrote a standalone closed-loop test for J2 that converts a target angle into encoder counts
  (4000 counts per revolution) and steps the motor until the joint is within a 0.1° tolerance. With the
  corrected scaling, J2 settles at **90.09°** for a 90° target (screenshot above).

## Software used

The firmware and HMI are Annin Robotics' and are not redistributed here: get them from the official
[ar4-hmi repository](https://github.com/Annin-Robotics/ar4-hmi) (Teensy sketch v3.0 on this build). They
are © Chris Annin under the Annin Robotics non-commercial license.
