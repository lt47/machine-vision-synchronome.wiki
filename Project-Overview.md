# machine-vision-synchronome

## Overview

The inspiration for this project is the Shortt-Synchronome free pendulum clock is a complex precision electromechanical clock invented in 1921 by William Hamilton Shortt. It was designed to be a more accurate clock than the earth itself. It works by using an electrically-impulsed pendulum to control a series of slave clocks, using a feedback loop; the pendulum swing moves a count wheel, which every half-minute, releases a gravity arm to give the pendulum a small, precise push (free of interference), as the gravity arm falls, it closes an electrical contact that sends a pulse to reset the arm and trigger the slave clocks to ensure synchronicity.

The aim of this project is to create a machine vision synchronome with accuracies of 1Hz and 10Hz in clock tick detection. The key issue to resolve in tackling this undertaking is that of multiple clock domains such as the processor clock, the physical analog clock which the camera apparatus is taking photos of, and likewise the digital stopwatch. The successful outcome of this project will be realized in the following:

* To have developed a match between the internal processor clock used in the program to an external clock tick or increment.
* Computer to real-world sync over time.
* Tracing for verification
* Utilize Yocto to generate a lightweight Linux image with integrated kernel drivers and services.

---
## Diagrams 

### Block Diagram
<img width="960" height="720" alt="MV Synchronome Block Diagram" src="https://github.com/user-attachments/assets/113ff97d-6b1f-479f-925a-8441a41d2eee" />

### State Diagram
<img width="960" height="720" alt="MV Synchronome State Diagram" src="https://github.com/user-attachments/assets/7415f6fa-c7e0-46bf-92c6-68cf7aff84d4" />


--- 
## Target Build System

The project uses **Yocto** to build a custom embedded Linux image for the Raspberry Pi 4.

---

## Hardware Platform

**Documentation**: [Yocto Raspberry Pi Support](https://github.com/agherzan/meta-raspberrypi)

* Raspberry Pi 4 8GB RAM
* 512GB Samsung EVO+ Micro SD Card
* Logitech C270 Webcam (Any webcam will do so far as it is 30FPS and UVC compliant.) 

---

## Open Source Projects Used

* [Yocto Project](https://www.yoctoproject.org/) – Custom embedded Linux build system

---

## Previously Discussed Content

* Yocto Build System 
* Concepts (Sleep and Timers, Kernel Debug techniques)
* Machine vision project from RTES course

---

## New Content

N/a 
---

## Shared Material

Running Yocto on Raspberry Pi: https://docs.yoctoproject.org/

---

## Source Code Organization

- **Main repository** – [source code for the project](https://github.com/lt47/machine-vision-synchronome)


---

## Group Overview

### Team Project Members

- **Laye Tenumah** – Planning and implementation.
- **Abdul Alsabbagh** – Planning and implementation.
---

## Schedule Page

The project schedule can be found on the [Project Schedule page](https://github.com/users/lt47/projects/1)
