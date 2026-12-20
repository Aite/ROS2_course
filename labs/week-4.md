# Lab 4 — Bring-Up Day: Pi, micro-ROS, Real Motors

> Week 4 of 8 · 2–3 h (+ likely overflow session) · *The week the wheels actually turn*

## Goals
- Raspberry Pi configured as a **companion computer**: headless Ubuntu Server 24.04 + ROS 2 Jazzy, SSH workflow.
- MCU firmware flashed with **micro-ROS**, bridged by `micro_ros_agent` on the Pi.
- Pi-side `base_driver` node: subscribes `/cmd_vel` → wheel speed commands; encoder ticks → wheel velocities. Your week-2 `fake_base` interfaces, but real.
- Drive the club robot with a keyboard **from your laptop, over WiFi**.

## Safety briefing (mentors, 10 min, non-negotiable)
1. **Wheels up.** First motor tests happen with the robot on a stand.
2. **E-stop in the motor power path** before any battery test; fuse on the battery lead.
3. Set firmware-side **command timeout**: no command for 300 ms → motors stop (a WiFi hiccup must never mean a runaway robot).
4. Limits: cap PWM/duty in firmware below "launches off the table".

## Part 1 — Pi bring-up checklist (45 min, mentors provide a flashed SD image)
- Boot Pi from the club image (Ubuntu Server 24.04 + `ros-jazzy-ros-base` + `micro_ros_agent` + your team's SSH key).
- Find it on club WiFi (`ping robotN.local`), `ssh ubuntu@robotN.local`.
- Workflow rule from today on: **code lives on laptops (git), not on the Pi.** Deploy with `git pull` + `colcon build` on the Pi (or cross `rsync`). Never "just quickly edit on the Pi."
- Verify DDS across the room: run `demo_nodes_py talker` on your laptop → `ros2 topic echo /chatter` on the Pi (and vice versa). If this fails, fix the network *now* (see syllabus §10; try a hotspot; escalate to mentors).

## Part 2 — MCU firmware (45 min)
Two tracks — teams pick by hardware (both are industry-legit):

**Track A — micro-ROS (recommended: ESP32)**
1. Arduino IDE + Library Manager → `micro_ros_arduino` (Jazzy-compatible release).
2. Mentors provide `base_firmware` sketch: creates micro-ROS node on serial transport; subscribes `Float32MultiArray` `/wheel_cmd` `[left, right]` (rad/s target); publishes `Int32MultiArray` `/encoder_ticks` at 20 Hz from interrupts; enforces the 300 ms command timeout + PWM caps.
3. Flash over USB. On the Pi:
   ```bash
   ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -v6
   ```
   → your MCU's topics appear in `ros2 topic list`. That's a $5 microcontroller as a full ROS 2 citizen.

**Track B — plain serial protocol (older Arduinos / custom boards)**
1. Define the line protocol on paper first: `C:+1.20,-0.85\n` (commands), `E:1234,1187\n` (ticks), with a checksum byte.
2. Pi-side `serial_bridge` node (pyserial): `/wheel_cmd` → serial writes; serial reads → `/encoder_ticks`.
3. Same timeout + cap rules, enforced in both sketch and bridge.

## Part 3 — The `base_driver` node on the Pi (60 min)
Port your week-2 `fake_base` design into `base_driver` (runs **on the Pi**):

1. **Kinematics — twist to wheels** (differential drive, wheel radius `r`, track width `b`):
   ```
   v, ω = twist.linear.x, twist.angular.z
   ω_left  = (v − ω·b/2) / r
   ω_right = (v + ω·b/2) / r
   ```
   Publish `/wheel_cmd`. Clamp to firmware caps.
2. **Odometry — wheels to twist** (integrate encoder ticks; Δticks → Δdistance per wheel `Δd_L, Δd_R`):
   ```
   Δs = (Δd_R + Δd_L)/2        Δθ = (Δd_R − Δd_L)/b
   x += Δs·cos(θ + Δθ/2);  y += Δs·sin(θ + Δθ/2);  θ += Δθ
   ```
   Publish `nav_msgs/Odometry` on `/odom` and broadcast the `odom → base_link` TF (transform broadcaster, covariance left generous — week 5's EKF will use it).
3. **Measure, don't guess, the constants**: wheel diameter (calipers), ticks/rev, track width. Better: wheel a known 2 m and calibrate ticks-per-meter; rotate 10 full turns for the effective track width.

## Part 4 — First drive (20 min)
```bash
# laptop:
ros2 run teleop_twist_keyboard teleop_twist_keyboard    # drive! gently!
# laptop, new terminal:
ros2 topic hz /odom
ros2 run rviz2 rviz2        # Odometry + TF → see the path you just drove
```

## Checkpoint (show a mentor)
1. Keyboard-driven run over WiFi, wheels-down, includes a stop on E-stop (physical button — watch `/odom` freeze too? discuss why it shouldn't).
2. `ros2 topic hz /encoder_ticks` ≈ 20 Hz stable.
3. RViz odometry trail of a ~2 m straight line + a 90° turn; state your measured drift.

## Homework (≤ 2 h, team)
- **Team README** (this becomes club infrastructure): wiring diagram, pin map, measured constants, commands to bring the robot up from cold. Next year's students inherit this.
- Drift experiment: 3× (2 m straight, 90° right ×4 = box). Record final pose error each time. Week 5 exists because of this table.
- Systemd unit file that starts `base_driver` + agent on boot (mentors provide a template).

## Stretch goals
- Add a `/battery_voltage` publisher on the MCU (voltage divider) — reuse your week-2 Telemetry message.
- RAMWAP "safety node": if `/odom` rate < 5 Hz while `cmd_vel` is being published → engage your week-2 E-stop service.

## Troubleshooting
| Symptom | Fix |
|---|---|
| `micro_ros_agent` starts, no topics | Baud mismatch (default 115200 — try 57600/9600 in sketch *and* agent), wrong `/dev/ttyUSB*`, or sketch predates agent start (reset MCU after agent is up) |
| Permission denied on ttyUSB | `sudo usermod -aG dialout $USER` + re-login |
| Motors buzz, robot doesn't move | Power: battery sag under load; measure voltage at the driver while driving |
| One wheel turns backwards | Sign flip in firmware pin map *or* `b` sign convention — fix at exactly one layer and document which |
| `/odom` garbage (jumps to NaN) | Encoder overflow in int math; ticks-per-rev wrong; noise on interrupt pins (twisted pair / pull-ups) |
| Robot moves without commands | Timeout not implemented; or someone else's `ROS_DOMAIN_ID` publishes `/cmd_vel` — **change the domain per team** |

## References
- micro-ROS overview & Arduino first steps: https://micro.ros.org/docs/overview/ and https://micro.ros.org/docs/tutorials/core/first_application_linux/
- `nav_msgs/Odometry` + publishing TF: https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/TF2/… (Writing a TF broadcaster)
- Diff-drive math: any "differential drive kinematics" reference; Articulated Robotics covers it end-to-end for DIY robots
