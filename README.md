<img src="assets/banner.svg" alt="Lukas Waller. Mechatronic Systems Engineering at the University of Windsor. Robotics, automation and embedded systems." width="100%">

**I build robot software, sensor networks and the interfaces people use to run them.**<br>
Seeking a **Summer 2027 co-op** in robotics and automation. I speak English, Swedish and French.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-lukas--waller-0a66c2?style=flat-square)](https://www.linkedin.com/in/lukas-waller/)
[![Try ExactForm](https://img.shields.io/badge/Try_it-ExactForm-e8b04b?style=flat-square)](https://exactform.pages.dev/)
[![Try Node3](https://img.shields.io/badge/Try_it-Node3-2b7951?style=flat-square)](https://wallerwatch.pages.dev/)

## Reinforcement learning in simulation

<table>
<tr><th width="50%">Balancing cube</th><th width="50%">Drone with a dead motor</th></tr>
<tr>
<td><img src="assets/cube.gif" alt="An untrained cube lies flat while the trained one stands on its corner" width="100%"></td>
<td><img src="assets/drone.gif" alt="A standard controller falls after losing a motor while the learned one keeps flying" width="100%"></td>
</tr>
<tr>
<td valign="top">A 15 cm cube tips itself up using three internal flywheels, then balances on one corner.</td>
<td valign="top">One learned controller holds position in wind and keeps flying after a motor stops. Made for the Lancer Autonomous Robotics Club.</td>
</tr>
</table>

| | Cube | Drone |
|:--|:--|:--|
| Physics | MuJoCo MJX | My own rigid-body model in JAX |
| Training | Copied a hand-written controller, then PPO in Brax | PPO in Brax |
| In parallel | 8,192 cubes | 8,192 drones |
| Steps | 126 million | 3 billion |
| Time on one Colab L4 GPU | 16 minutes | 30 minutes |
| Independent test | **199 of 200** stood on a corner | **39 of 40** flights passed with a dead motor in 6 m/s wind. The standard controller passed none. |

<details>
<summary><b>What keeps the simulation honest</b></summary>
<br>

- **Cube:** 0.20 N·m motors, a 4,500 RPM wheel limit and a 5 N·m brake. The motors can't tip the cube directly, which would take about 1.1 N·m, so it has to spin up and brake.
- **Drone:** 65% of training flights lose a motor completely and 15% lose part of one. The controller is never told. It works that out from the last 0.1 s of commands and rotation rates.
- **Both:** mass, motor strength, sensor error and command delay change in every run. Final tests use a separate, finer simulation.
- **Not done yet:** neither has run on real hardware.

</details>

General framework: [`mechatronics-rl-lab`](https://github.com/lukaswaller/mechatronics-rl-lab)

## Code you can read

| Repository | What it does | Built with |
|:--|:--|:--|
| [**ExactForm Engine**](https://github.com/lukaswaller/HoldyFoldy) | Keeps fractions, roots and π exact instead of rounding. `0.1 + 0.2` gives `3/10`. Checked against 800 expressions with no wrong digits. | TypeScript |
| [**mechatronics-rl-lab**](https://github.com/lukaswaller/mechatronics-rl-lab) | GPU physics and reinforcement learning for mechatronics, with realistic motor, sensor and noise limits. | Python, JAX, MuJoCo MJX, Brax |
| [**Meteor2025**](https://github.com/Mathieu-Poirier/Meteor2025) | Our NASA Space Apps team project. Loads real asteroid orbits and shows them in 3D. | Three.js, FastAPI, NASA NEO API |

## Systems I work on

| Project | My work | Stack |
|:--|:--|:--|
| **NoirNode** at STILFOLD, Stockholm<br><sub>Mechatronics Intern</sub> | Built the control interface for a six-axis robot and steel folder. It brings 39+ ROS 2 topics from three devices into one view and is used daily. | ROS 2, Python, FastAPI, WebSockets |
| **Node3**<br><sub>Founder</sub> | Greenhouse monitoring and relay control, from wiring and firmware to the dashboard. Licensed to a UWindsor research lab. | ESP32, FreeRTOS, PostgreSQL, React |
| **UWindsor Mars Rover**<br><sub>Software and Outreach Lead</sub> | ROS 2 packages for GPS routes at 5 Hz and a camera hub for the remote operator. I lead the ROS 2 redesign. | Jetson Orin, ROS 2, u-blox ZED-F9P |
| **Atomic Agriculture Lab**<br><sub>Student Researcher</sub> | Lighting, irrigation and fertigation for research on matching greenhouse demand to nuclear power. | Fertigation, grow lighting, Node3 |

<sub>The code for these is private. I'm happy to walk through the work.</sub>

```mermaid
flowchart LR
  S[Temperature, humidity,<br>light, soil sensors] --> E[ESP32 nodes<br>C++ and FreeRTOS]
  E -->|readings| D[(PostgreSQL)]
  D --> R[React dashboard]
  R -->|commands| E
  E --> L[Relays for<br>greenhouse equipment]
```

<p align="center"><sub>How Node3 fits together</sub></p>

## Toolbox

- **Robotics:** ROS 2 (rclpy), Foxglove, rosbag, forward kinematics, PLC and sensor integration, machine vision
- **Embedded:** ESP32, Arduino, FreeRTOS, Raspberry Pi, Jetson Orin, I²C, UART, PWM, ADC
- **Software:** Python, C++, TypeScript, React, FastAPI, PostgreSQL, WebSockets, Linux, Git
- **Simulation:** MuJoCo, JAX, Brax
- **Design:** KiCad, SolidWorks, AutoCAD
