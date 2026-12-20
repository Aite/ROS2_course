# ROS 2 for Real Robots

**An 8-week club course — from first node to an autonomous, AI-enabled robot.**

| | |
|---|---|
| **Format** | 8 sessions × 2–3 h (lecture ≈ 45 min + hands-on lab) + ~2 h homework/week |
| **Audience** | 2nd/3rd-year IT faculty students in the university robotics club |
| **Prerequisites** | Python (functions, classes, pip/venv), algorithms & data structures. Some students have Arduino or LEGO robotics experience — helpful, not required. |
| **Language** | Python only (`rclpy`) |
| **Hardware** | Club-owned DIY robots (Arduino/ESP32-class MCU + motor drivers + Raspberry Pi brain), one per team of 2–3 students |
| **End goal** | Program a real robot — or a system of robots — in ROS 2, integrated with sensors, AI, external systems, and a Raspberry Pi companion computer |

---

## 1. Course philosophy

1. **Interface-first, then hardware.** Students design nodes against clean ROS 2 interfaces in simulation *before* real motors spin (weeks 2–3), then swap in real hardware (week 4). This is how professional robot software is built, and it means nobody debugs kinematics *and* wiring at the same time.
2. **The robot is a distributed system.** By design, the course architecture mirrors real robots: the laptop, the Raspberry Pi, and the microcontroller all run ROS 2 and discover each other over the network. "AI runs on the laptop, motors on the Pi" falls out of the architecture for free in week 7 — that's the moment the course is building toward.
3. **Every week ends with a working thing.** Each lab has a concrete checkpoint demoed on the student's own robot or sim — no week is pure theory.
4. **Arduino knowledge is an asset, not a prerequisite.** Week 4 explicitly bridges "the sketch you wrote for one board" → "one node in a network of programs."

## 2. Learning outcomes

By the end of the course a student can:

1. Structure a robotics application as ROS 2 packages and nodes (pub/sub, services, actions, parameters, custom interfaces, launch files).
2. Develop and debug with the CLI (`ros2` tools), RViz2, and log introspection.
3. Reason in coordinate frames: read/write TF2 transforms, understand `map → odom → base_link → sensors`.
4. Implement differential-drive kinematics both ways: `cmd_vel` → wheel speeds, encoder ticks → odometry.
5. Set up a Raspberry Pi companion computer (headless Ubuntu + ROS 2, SSH workflow, systemd autostart) bridged to an MCU via micro-ROS or a serial protocol.
6. Process sensor data: IMU, encoders, camera (OpenCV via `cv_bridge`), and fuse sources with `robot_localization` (EKF).
7. Run SLAM (`slam_toolbox`) and autonomous navigation (Nav2) on a real robot, tuned to that robot.
8. Integrate AI (edge/offloaded object detection; optional LLM/voice interface) and external systems (rosbridge web dashboard) into the robot.
9. Deliver a team capstone: written spec, live demo, honest retro.

## 3. The stack (pin these versions club-wide)

| Component | Version | Where |
|---|---|---|
| OS (laptops + Pi) | Ubuntu 24.04 LTS "Noble" | laptops: native or dual-boot; Pi: Ubuntu Server 24.04 |
| Middleware | ROS 2 **Jazzy Jalisco** (LTS, supported to May 2029) | `ros-jazzy-desktop` (laptops), `ros-jazzy-ros-base` (Pi) |
| Simulator | Gazebo **Harmonic** | `ros-jazzy-ros-gzharmonic` |
| Navigation | Nav2 (Jazzy) | `ros-jazzy-navigation2`, `ros-jazzy-nav2-bringup` |
| SLAM | `slam_toolbox` | `ros-jazzy-slam-toolbox` |
| Fusion | `robot_localization` | `ros-jazzy-robot-localization` |
| MCU bridge | micro-ROS (`micro_ros_arduino` + `micro_ros_agent`) | latest Jazzy-compatible release |
| Vision | OpenCV + `cv_bridge`, optional ONNX Runtime / TFLite | pip/apt |
| Web bridge | `rosbridge_suite` + roslibjs | `ros-jazzy-rosbridge-suite` |
| Python | 3.12 (system) | — |

> **Why Jazzy and not Humble or Lyrical Luth?** Humble (22.04) reaches end-of-life in May 2027 — a course starting now shouldn't install it. The 2026 LTS (Lyrical Luth, Ubuntu 26.04) is supported until 2031 but its tutorial/hardware ecosystem is still settling; Jazzy has the mature docs, Gazebo pairing (Harmonic), Nav2, and micro-ROS support. Migrating Jazzy→Lyrical later is a good club exercise. Community guidance in 2026 points beginners to Jazzy for the same reasons.

## 4. Course architecture (memorize this picture)

```
        ┌───────────────────────── WiFi / club network (DDS discovery) ─────────────────────────┐
        │                                                                                      │
┌───────┴────────┐                                                              ┌──────────────┴───────┐
│ STUDENT LAPTOP │                                                              │   RASPBERRY PI      │
│ Ubuntu 24.04   │                                                              │   (companion brain)  │
│ - dev + build  │                                                              │ Ubuntu Server 24.04  │
│ - RViz2, Gazebo│                                                              │ - base_driver node   │
│ - Nav2 planner │                                                              │ - sensor nodes       │
│ - AI inference │                                                              │ - micro_ros_agent    │
│ - web dashboard│                                                              │ - systemd autostart  │
└────────────────┘                                                              └──────────┬───────────┘
                                                                                       USB/UART
                                                                           ┌──────────────┴───────────┐
                                                                           │  ESP32 / ARDUINO MCU    │
                                                                           │  micro-ROS firmware     │
                                                                           │  - motor PWM (driver FETs)
                                                                           │  - wheel encoders       │
                                                                           │  - IMU                  │
                                                                           └─────────────────────────┘
```

All three computers run ROS 2 and discover each other automatically — a topic published on the Pi is visible on the laptop with zero configuration. This one fact powers half the course.

## 5. Week-by-week

| Wk | Theme | Lab checkpoint (demo to pass) |
|----|-------|-------------------------------|
| 1 | The ROS 2 mental model — install, nodes, topics | Your own pub/sub pair running, inspected with CLI tools |
| 2 | The toolbox — custom interfaces, services, actions, params, launch | A "fake base driver" driven entirely from the CLI, with a safety watchdog |
| 3 | Robots are geometry — URDF, TF2, Gazebo sim, RViz2 | Wall-follower behavior in simulation |
| 4 | Bring-up day — Pi, micro-ROS, real motors | Drive the real robot by keyboard, over WiFi |
| 5 | Sensing — odometry, IMU fusion, camera + OpenCV | Fused odometry visible in RViz + camera tracking a target |
| 6 | Autonomy — SLAM + Nav2 | Robot patrols between ≥2 waypoints autonomously |
| 7 | Intelligence & integration — AI perception, web dashboard, multi-robot | One integration track working on the real robot |
| 8 | Capstone demo day | Team demo + architecture walkthrough + retro |

**Narrative arc:** *simulate → make it real → make it see → make it autonomous → make it smart → show it off.*

Details and lab briefs: [`labs/week-1.md`](labs/week-1.md) … [`labs/week-8.md`](labs/week-8.md).

### Before Week 1 (students do at home)
- Dual-boot or dedicate a laptop to Ubuntu 24.04 (native — VMs/WSL2 are fine for weeks 1–3 only and painful for hardware weeks). Minimum: x86_64, 8 GB RAM (16 GB recommended), 30 GB free.
- Work through a 30-minute Linux command-line primer (provided in lab 1).
- Optional: watch "ROS 2 in 5 minutes" level intros linked in lab 1.

## 6. Capstone project

- **Teams:** 2–3 students per robot. **Spec due end of week 7** (one page: goal, architecture diagram, node/topic list, division of labor, top 2 risks). Demo in week 8 (10 min: live demo + architecture walkthrough + what broke and what you learned).
- **Suggested projects:** room delivery bot (navigate to marked zones); security patrol with person detection + web dashboard alerts; follow-me robot; two-robot cargo relay; voice/LLM-commanded "waiter bot"; map-diff detection ("what changed in the club room?"); leader-follower pair; mini search-and-rescue (find a colored marker and report its map coordinates).

### Capstone rubric (30 pts)
| Criterion | Pts |
|---|---|
| Working demo on the real robot (or sim if hardware dies, with honest explanation) | 10 |
| Architecture quality: sensible nodes, interfaces, launch files; no god-node | 6 |
| Spec realism vs. delivered scope; how risks were handled | 4 |
| README: how to run it, wiring, parameters — usable by next year's club | 5 |
| Retro: failures understood, not hidden | 3 |
| Peer feedback (helping other teams during weeks 7–8) | 2 |

## 7. Assessment (club-style, low-stakes)

| Component | Weight |
|---|---|
| Lab checkpoints, weeks 1–7 (show the checkpoint to a mentor; pair work encouraged) | 60% |
| Capstone (rubric above) | 30% |
| Club citizenship — helping other teams debug counts double | 10% |

Completion ≥ 80% earns the club's **"Robot Wrangler"** badge and, more usefully, keys to the robots.

## 8. Hardware appendix

### Per-robot bill of materials (the club's existing DIY robots)
Assume teams already have chassis + motors; verify each robot against this list in week 3 (shopping list gap-fill is a week-3 homework output):

| Part | Recommendation | Notes |
|---|---|---|
| Companion computer | Raspberry Pi 4 (4 GB) or Pi 5 | Pi 3B+ works but tight; Pi Zero 2 too weak for camera work |
| Storage/power | 32 GB+ A2 microSD; 5 V/5 A supply, or 2S-3S battery → 5 V buck (≥3 A) | Brownouts masquerade as software bugs — budget power first |
| MCU | ESP32 (recommended) or Arduino Nano/Mega class | ESP32: fast, cheap, good micro-ROS support |
| Motor driver | TB6612FNG / DRV8833 (small robots), BTS7960 (bigger motors) | Match to motor current |
| Motors | DC gearmotors **with encoders** | Encoders are non-negotiable for odometry (week 5) |
| IMU | MPU-6050 min., MPU-9250 / ICM-20948 better | Any I²C 6/9-DOF works |
| Rangefinder (week 6) | RPLidar A1/C1 class 2D LiDAR | Fallback: depth camera (Astra / Realsense D435) via `depthimage_to_laserscan`; last resort: run week 6 in Gazebo |
| Camera (weeks 5, 7) | Pi Camera Module 3 or USB webcam | |
| Safety | Big red mushroom e-stop in motor power path; fuse on battery lead; wheels-off-ground bench mode | Mandatory before week 4 |

### Laptop requirements
x86_64, ≥8 GB RAM (16 GB recommended for Gazebo), 30 GB free, Ubuntu 24.04 **native** (dual-boot fine). VMs/WSL2 are acceptable for weeks 1–3 (simulation only) but USB/serial and WiFi multicast pain makes them unusable for hardware weeks — pair VM users with a native-Ubuntu teammate.

## 9. Resources

**Core references**
- ROS 2 Jazzy tutorials — https://docs.ros.org/en/jazzy/Tutorials.html
- Nav2 documentation — https://docs.nav2.org/
- micro-ROS — https://micro.ros.org/docs/overview/
- Gazebo docs — https://gazebosim.org/docs
- `robot_localization` docs — https://docs.ros.org/en/jazzy/p/robot_localization/
- *A Concise Introduction to Robot Programming with ROS2* (González-Deleito & Hürlimann, open-access PDF) — best free companion book

**Video (great for club screening sessions)**
- Articulated Robotics (Josh Newans) — "Getting Ready to Build Robots with ROS" series; the closest thing to this course's path on YouTube (URDF → Gazebo → diff-drive → localization)
- ROS2Lab, Robotics with Fra, Robotics Back-End — solid alternative walkthroughs

**Community:** ROS Discourse (https://discourse.ros.org/), r/ROS2, answers.ros.org.

## 10. Instructor notes

**Session rhythm:** 45 min concept (live demos, not slides-first) → 90–150 min lab → 10 min closing checkpoint circle where each team shows one thing.

**Prep per week** (each lab brief has its own checklist): flashed spare SD cards; firmware sketches that compile; a known-good "golden robot" kept by mentors; fallback simulation for every hardware lab; printed wiring diagrams.

**Known failure modes to pre-empt:**
- **Club WiFi blocks multicast** → DDS discovery fails. Test the room *before* week 4; fallbacks: mobile hotspot, wired switch, or Fast DDS/Cyclone DDS tuning (`RMW_IMPLEMENTATION`).
- **USB permissions** → add user to `dialout`; check with `ls -l /dev/ttyUSB*`.
- **Power brownouts** on the Pi when motors stall → separate supplies/buck, measure before week 4.
- **`use_sim_time` left on** after week 3 → "why is everything frozen in real life" (classic).
- **SD card corruption** → keep the club robot image backed up; students develop on laptops and `rsync`/`git pull` to the Pi, never edit on the Pi directly.

**Version-decision sources (Dec 2026):** ROS 2 Jazzy release/support pages ([docs.ros.org](https://docs.ros.org/en/jazzy/Releases.html), [The Robot Report](https://www.therobotreport.com/ros-2-jazzy-jalisco-released-osrf)); community Jazzy-vs-Humble guidance; Autoware support timeline confirming Jazzy EOL May 2029 ([GitHub issue](https://github.com/autowarefoundation/autoware/issues/7404)).
