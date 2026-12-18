# Robot Arm

### IR Remote-Controlled Robotic Arm & Crane Replica

**Robot Arm** is a hardware and embedded systems project developed as an academic experiment to simulate a remote-controlled crane machine. Built using an Arduino microcontroller programmed in C++, servo motors, an infrared (IR) receiver sensor, and breadboard circuitry, it enables precise wireless control to grip, lift, and move small objects.

The project demonstrates microcontroller programming, PWM servo actuation, infrared signal decoding, and electromechanical hardware integration.

---

## Project Preview

A visual preview of this project, including available images and videos, can be explored through my official portfolio website.

* **Portfolio:** [https://swarnamalidassanayake.github.io/swarnamali-portfolio/](https://swarnamalidassanayake.github.io/swarnamali-portfolio/)
* **Projects Category:** Hardware & Robotics

Visitors can explore the available project images and video demonstrations through the Projects section of my portfolio.

---

## Features

* **IR Remote-Controlled Operation** – Wireless command reception using an infrared remote controller and IR receiver sensor.
* **Object Lifting & Relocation** – Grip, raise, rotate, and place lightweight objects accurately across a workspace.
* **Servo Motor-Based Articulation** – Smooth, controlled joint movement powered by multiple PWM-driven servo motors.
* **Multi-Directional Arm Control** – Independent axis control for base rotation, vertical lift, forward reach, and claw/hook actuation.
* **Compact Robotic Design** – Clean, modular breadboard wiring and lightweight structural assembly suitable for desktop testing.

---

## Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **Arduino (C++)** | Embedded firmware for decoding IR signals and controlling servo motor angles |
| **Arduino Microcontroller** | Central processing unit coordinating sensor inputs and motor outputs |
| **Servo Motors** | Precise angular positioning for multi-axis arm and gripper movement |
| **IR Sensor & Remote** | Wireless infrared signal transmission and decoding for user control |
| **Breadboard & Electronics** | Power distribution, jumper wiring, and hardware prototyping |

---

## Design Philosophy

Robot Arm is built around the goal of translating wireless user inputs into reliable, smooth mechanical motion.

The primary design philosophy focuses on:

* **Precision Control** – Map IR remote button signals to calibrated servo increments for steady object handling.
* **Responsive Feedback** – Minimize signal latency between remote key presses and mechanical movement.
* **Hardware Simplicity** – Use accessible, modular electronic components and clean breadboard layouts for easy troubleshooting.
* **Safety & Stability** – Constrain servo rotation limits in code to prevent mechanical strain or jerky drops.
* **Maintainability** – Write clean, well-structured Arduino C++ code for straightforward pin mapping and calibration.

The goal is to create a practical, functional robotic crane prototype that bridges embedded software with real-world physical actuation.

---

## Development Status

**Status:** Completed (Academic / Hardware Experiment Project)

Robot Arm operates as a functional IR-controlled robotic crane prototype and can be expanded with automated movement sequences or wireless app control in the future.

---

## Future Development

Potential improvements and future enhancements for Robot Arm include:

* **Record & Replay Automation** – Allow the arm to memorize and loop repetitive pick-and-place movement sequences.
* **Bluetooth / Wi-Fi Mobile Control** – Add an HC-05 Bluetooth or ESP32 module to control the arm via a smartphone app.
* **Joystick Control Module** – Support dual analog joysticks for smoother proportional speed and angle control.
* **Ultrasonic Object Detection** – Integrate an ultrasonic distance sensor to automatically detect objects within reach.
* **3D-Printed Structural Frame** – Upgrade the chassis with custom 3D-printed links for increased payload capacity and durability.

---

## Copyright & Ownership

Robot Arm is an original academic hardware project created under the Bigmate brand.

**Copyright © 2026 Swarnamali Dassanayake. All rights reserved.**

All rights to the project source code, circuit design, implementation, and associated materials are reserved by the project owner.

No license is granted for copying, modifying, distributing, or using this project's source code without prior written permission from the copyright owner.

---

## Author

**Swarnamali Dassanayake**  
*BSc (Hons) in Software Engineering*

* **Portfolio:** [https://swarnamalidassanayake.github.io/swarnamali-portfolio/](https://swarnamalidassanayake.github.io/swarnamali-portfolio/)
* **GitHub:** [https://github.com/SwarnamaliDassanayake](https://github.com/SwarnamaliDassanayake)
* **LinkedIn:** [https://www.linkedin.com/in/swarnamali-dassanayake-b97639226/](https://www.linkedin.com/in/swarnamali-dassanayake-b97639226/)

*Designed and developed by Swarnamali Dassanayake | Bigmate*
