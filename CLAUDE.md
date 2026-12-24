# CLAUDE.md

Docs-only repository: course materials for the university robotics club's ROS 2 course. No build, no tests — verification is editorial review of the markdown.

## Confirmed course parameters (user decisions — do not change unilaterally)

- 8 weeks × 2–3 h sessions; club setting, not for-credit; assessment = lab checkpoints (60%) + capstone (30%) + club citizenship (10%)
- Audience: 2nd/3rd-year IT students (Python, algorithms & data structures; some Arduino/LEGO background)
- **Python only** (`rclpy`) — no C++ track
- Hardware: club-owned **custom/DIY robots** (exact models unspecified — labs handle variance with tracks: micro-ROS vs. serial bridge; LiDAR vs. depth-cam vs. simulation)
- Students use native Ubuntu laptops; VM/WSL2 discouraged beyond week 3

## Pinned versions (course-wide; rationale in syllabus §3)

Ubuntu 24.04 LTS · ROS 2 **Jazzy** LTS (chosen Dec 2026 over near-EOL Humble and early Lyrical Luth; supported to May 2029) · Gazebo **Harmonic** · Nav2 · slam_toolbox · robot_localization · micro-ROS · rosbridge_suite. Keep all commands/examples consistent with these.

## File map

- `syllabus.md` — philosophy, outcomes, stack, architecture diagram, week table, capstone rubric, hardware BOM, instructor notes, sources
- `labs/week-1.md` … `labs/week-8.md` — lab briefs
- `mentor/hardware-checklist.md` — inventory verification sheet: alternatives grouped per functional need, impact-if-missing map, shopping priorities. Keep consistent with the syllabus BOM (§8) when either changes

## Content conventions

- Every lab follows the same skeleton: context quote line → Goals → Concepts recap → Parts (numbered, with commands) → **Checkpoint** (what to demo to a mentor) → Homework (≤ 2 h) → Stretch goals → Troubleshooting table → References
- Commands are copy-pasteable and version-accurate for Jazzy; point to official docs for anything likely to churn (install steps) instead of duplicating
- Hardware labs always name a simulation/low-cost fallback
- Safety content (e-stop, wheels-up testing, command timeout) is mandatory in any lab that spins motors — preserve it when editing week 4+

## Open TODOs (mentor-side artifacts referenced by labs)

1. `course_diffbot_sim` Gazebo Harmonic sim package (week 3)
2. micro-ROS `base_firmware` sketch + serial-protocol fallback sketch (week 4)
3. `ekf.yaml` and `nav2_params.yaml` templates with TODO markers (weeks 5–6)
4. rosbridge `dashboard.html` (week 7) + pretrained SSD-MobileNet/YOLO-fast model (ONNX/TFLite) with `detector_node` skeleton
5. Pre-flashed Raspberry Pi SD club image; systemd unit templates; week-6 fallback Gazebo world file

When creating these, put them in a separate directory (e.g. `mentor/` or a sibling repo) so student-facing docs stay self-contained.
