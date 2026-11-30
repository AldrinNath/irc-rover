# VYOMA: IRC Mars Rover, Team Vicharaka, IISc

**VYOMA** is our new four-wheeled, independently steered rocker rover built by **Team Vicharaka (IISc Bangalore)** for the **International Rover Challenge (IRC)**. It is teleoperated and semi-autonomous, designed for the Mars-analogue missions: science sampling, object reconnaissance and delivery, and equipment servicing.

<p align="center">
  <img src="images/rover.jpg" alt="Vicharaka rover on grass with the arm and mast" width="75%">
</p>

## 🏆 IRC 2026: 15th internationally

In our **first year at the competition**, Team Vicharaka represented IISc at the **International Rover Challenge 2026** at Manipal Institute of Technology with our **2025-generation rover**, a six-wheel rocker-bogie. We placed **15th overall internationally**, ahead of several long-established teams, including IIT Bombay's, who have competed for over five years. We scored especially well in the **Bio-Science mission** and the **EDMO mission** (robotic arm design, control and manipulation).

| Team Vicharaka at IRC 2026 | Final rankings |
| --- | --- |
| ![Team Vicharaka with the rover at IRC 2026](images/irc2026_team.jpg) | ![IRC 2026 rankings, Vicharaka 15th](images/irc2026_rankings.jpg) |

Building on that experience, the team designed **VYOMA**, the new four-wheel rover described below, for the next season.

## My role

I'm the **Technical Lead** of the team. My main contributions:

- **Electronics (team project):** worked with the electronics team on the motor driver boards, planned the main power distribution, and wired the rover
- **CAD:** the **chassis** design and the full **rover assembly** files

The 6-DOF robotic arm I worked on has its own repo: **[6dof-robotic-arm](https://github.com/AldrinNath/6dof-robotic-arm)**.

## Electrical system (team project)

The rover's electronics were designed and built as a team by Team Vicharaka's electronics subsystem.

<p align="center">
  <img src="images/pcbs.jpg" alt="Power distribution board and driver PCB renders" width="85%">
  <br><em>Team Vicharaka's custom PCBs: power distribution board (left) and driver boards (right)</em>
</p>

- **Battery:** custom **18 V 5S Li-ion pack (453 Wh)**, swappable in under 30 s
- **Protection chain:** battery → energy logger → **kill switch** (isolates every load) → battery monitoring/protection PCB → **power distribution board**
- **Rails:** regulated **5 V / 12 V / 18 V** from DC-DC buck and boost converters
- **Per-module safety:** each module has its **own fuse, power monitor and remote on/off**, so a fault stays in one subsystem
- **Motor drivers:** DC motor driver PCB for the wheels, stepper driver PCB for steering and arm joints, both commanded by an **STM32** over **CAN FD**, with overcurrent, undervoltage and thermal failsafes
- **Telemetry:** power and fault data go to the base station through the Jetson

<p align="center">
  <img src="images/power_architecture.png" alt="Rover electrical block diagram: power, data and CAN lines" width="85%">
  <br><em>Electrical architecture: power (red), data and CAN lines</em>
</p>

## Mechanical design

- **Chassis:** a 6063 aluminium **20×20 extrusion** frame clad in 1.5 mm aluminium sheet, divided into bays for the battery, electronics and arm. The box hangs between the rockers to keep the centre of mass low.
- **Suspension:** a straight **rocker** beam on each side, pivoting at its midpoint, with the two sides coupled by a **differential bar** so all four wheels stay on the ground
- **Drivetrain:** four **250 W planetary-geared DC servo motors** (~25 N·m each, with encoders) in **30 cm hybrid wheels** (PETG-CF hub, aluminium spokes, TPU grouser tread)
- **Steering:** each wheel is steered by a **closed-loop stepper through a 15:1 reduction** (~18 N·m), allowing Ackermann, **point turns and crab motion**
- **Sizing:** a 30° climb at the 65 kg limit needs ~15.2 N·m per wheel, so 25 N·m gives about a **1.65× margin**

## Rest of the system

<p align="center">
  <img src="images/data_architecture.png" alt="Rover data and control architecture" width="85%">
</p>

- **Compute:** NVIDIA Jetson Orin (ROS 2, EKF localisation, LiDAR-inertial odometry, Hybrid A* planning), Raspberry Pis for camera streams, and STM32s for real-time motor control
- **Sensors:** Unitree L2 4D LiDAR, GNSS and compass, an Intel RealSense D455 on the arm, and navigation webcams
- **Comms:** 5.8 GHz Ubiquiti Rocket AC link, with a 2.4 GHz SkyDroid backup for manual control and remote stop

---

*Team Vicharaka is the student robotics club of the Indian Institute of Science, Bangalore: [vicharaka.iisc.ac.in](https://vicharaka.iisc.ac.in/). The rover is a team effort across the mechanical, electronics, arm, software and science subsystems.*
