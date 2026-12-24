# ROS 2 for Real Robots

An **8-week hands-on course** for the university robotics club: from your first ROS 2 node to an autonomous, AI-enabled robot with a Raspberry Pi companion computer.

Built for IT-faculty students (2nd/3rd year) who know Python and algorithms — Arduino or LEGO robotics experience helps but isn't required.

| | |
|---|---|
| **Format** | 8 sessions × 2–3 h (lecture + lab) + ~2 h homework |
| **Language** | Python only (`rclpy`) |
| **Hardware** | Club-owned DIY robots — ESP32/Arduino MCU + motor drivers + Raspberry Pi |
| **Stack** | Ubuntu 24.04 · ROS 2 **Jazzy** LTS · Gazebo Harmonic · Nav2 · slam_toolbox · robot_localization · micro-ROS · rosbridge |

## Course arc

*simulate → make it real → make it see → make it autonomous → make it smart → show it off*

| Week | Theme | Lab checkpoint |
|------|-------|----------------|
| 1 | The ROS 2 mental model — install, nodes, topics | Your own pub/sub pair, inspected with CLI tools |
| 2 | Interfaces, services, actions, params, launch | A "fake base driver" driven entirely from the CLI |
| 3 | URDF, TF2, Gazebo simulation, RViz2 | Wall follower in simulation |
| 4 | Bring-up day — Pi, micro-ROS, real motors | Drive the real robot by keyboard over WiFi |
| 5 | Odometry, IMU + EKF fusion, camera + OpenCV | Fused odometry in RViz + visual servo to a target |
| 6 | Autonomy — SLAM + Nav2 | Autonomous waypoint patrol with obstacle handling |
| 7 | AI detection, web dashboard, multi-robot | One integration track working on real hardware |
| 8 | Capstone demo day | Team demo + architecture walkthrough + retro |

## Repository layout

```
syllabus.md       course overview: outcomes, architecture, rubrics, hardware BOM, instructor notes
labs/week-1.md … week-8.md   one lab brief per session
mentor/           club-side artifacts (start with hardware-checklist.md — verify what the club owns)
CLAUDE.md         working notes for AI-assisted maintenance of these materials
```

Start with [`syllabus.md`](syllabus.md) — it links everything else.

## Getting started

**Students:** before week 1, install Ubuntu 24.04 natively on your laptop (dual-boot is fine; VMs/WSL2 only survive weeks 1–3) and work through the Linux command-line primer linked in [`labs/week-1.md`](labs/week-1.md).

**Mentors:** each lab brief has an *instructor prep* section. Some referenced artifacts (simulation package, firmware sketches, EKF/Nav2 parameter templates, rosbridge dashboard, pretrained detection model) are club-side TODOs — tracked in the roadmap section of `CLAUDE.md`.

## Status

Materials v1 — complete syllabus and 8 lab briefs, classroom-tested content pending. See `CLAUDE.md` for the mentor-artifact roadmap.

## License

[MIT](LICENSE) © 2026 Alaeddin Alzeybek
