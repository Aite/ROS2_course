# Lab 2 — The Toolbox: Interfaces, Services, Actions, Parameters, Launch

> Week 2 of 8 · 2–3 h · *From "two chat nodes" to "a robot-shaped API"*

## Goals
- Define custom `.msg`, `.srv`, and `.action` interfaces.
- Implement a service server, an action server with feedback, and parameterized nodes.
- Tie a whole system together with a launch file.
- Meet **`fake_base`** — a simulated robot driver you'll design now and replace with real hardware in week 4.

## Why this lab matters
Week 1's nodes were toys. Real robots are APIs on wheels: *set mode* (service), *drive 1.2 m forward* (action with feedback), *max speed* (parameter). Today you design that API against a **fake** driver node, so when the real motors arrive the interface is already tested. This is the single most transferable skill of the course.

## Concepts recap (45 min)
- **Topics** = stream (sensor data). **Services** = request/response, fast (toggle E-stop). **Actions** = long-running with feedback + cancellation (drive to pose).
- **Custom interfaces** live in their own `ament_cmake` package (Python packages can't generate them).
- **Parameters** = node config (declared, typed, settable from CLI/launch/YAML).
- **Launch files** = start N nodes with parameters, one command.
- QoS in one slide: sensor data = `best_effort` + small queue; commands = `reliable`.

## Part 1 — Interfaces package (30 min)
```bash
cd ~/ros2_course/src
ros2 pkg create my_bots_interfaces --build-type ament_cmake
mkdir my_bots_interfaces/msg my_bots_interfaces/srv my_bots_interfaces/action
```
- `msg/Telemetry.msg`:
  ```
  std_msgs/Header header
  float32 battery_percent
  float32 temperature_c
  uint32 uptime_s
  bool estop_engaged
  ```
- `srv/SetMode.srv`:
  ```
  uint8 MODE_IDLE=0
  uint8 MODE_MANUAL=1
  uint8 MODE_AUTO=2
  uint8 mode
  ---
  bool success
  string message
  ```
- `action/DriveDistance.action`:
  ```
  float32 distance_m      # +forward / -backward
  float32 max_speed_mps
  ---
  float32 traveled_m
  ---
  float32 progress_percent
  float32 remaining_m
  ```
Wire them up in `CMakeLists.txt` (`rosidl_generate_interfaces`) and `package.xml` (`rosidl_default_generators`/`runtime` deps), then:
```bash
cd ~/ros2_course && colcon build --packages-select my_bots_interfaces
ros2 interface show my_bots_interfaces/action/DriveDistance   # verify
```

## Part 2 — The `fake_base` driver node (60 min)
Package `my_first_bots` (or a new `bot_core`). Node `fake_base`:
- Subscribes `/cmd_vel` (`geometry_msgs/Twist`); integrates a dead-simple 2D kinematic model at 20 Hz; publishes `my_bots_interfaces/Telemetry` at 1 Hz (simulated battery draining, `estop_engaged` flag).
- **Service server** `~/set_mode` (`SetMode`): only allows `cmd_vel` motion in `MODE_MANUAL` or `MODE_AUTO`.
- **Action server** `drive_distance`: pretends to drive (integrate position), publishes feedback at 5 Hz, supports cancellation, succeeds on reaching the target.
- **Parameters** (declare in `__init__`): `wheel_base_m` (default 0.2), `max_speed_mps` (0.5), `battery_drain_per_min` (1.0).

## Part 3 — Drive it from the CLI (30 min)
```bash
ros2 launch my_first_bots fake_base.launch.py
# in another terminal:
ros2 param get /fake_base max_speed_mps
ros2 param set /fake_base max_speed_mps 0.3
ros2 service call /fake_base/set_mode my_bots_interfaces/srv/SetMode "{mode: 1}"
ros2 topic pub -r 10 /cmd_vel geometry_msgs/Twist "{linear: {x: 0.2}}"
ros2 action send_goal /fake_base/drive_distance my_bots_interfaces/action/DriveDistance "{distance_m: 1.5, max_speed_mps: 0.4}" --feedback
ros2 action list   # watch the goal appear/disappear
```

## Part 4 — Watchdog node + launch file (30 min)
- Node `watchdog`: a service `~/engage_estop` that latches `estop_engaged=true` in `fake_base` (add a `~/clear_estop` too, or make set_mode clear it). While engaged, `fake_base` ignores `/cmd_vel` and fails `drive_distance` goals.
- `fake_base.launch.py` starts both nodes with a YAML parameter file, including remapping so the launch works unchanged on the real robot later.

## Checkpoint (show a mentor)
1. `drive_distance` goal of 1.5 m completes with visible feedback; cancel one mid-flight and show it aborts cleanly.
2. Engage the E-stop; show `cmd_vel` being ignored; clear it.
3. Change `max_speed_mps` via launch-file YAML (not CLI) and prove it took effect.

## Homework (≤ 2 h)
- Add a `BatteryLow` **condition** to your watchdog: below 20%, auto-engage E-stop. Test by setting `battery_drain_per_min` absurdly high.
- Make `drive_distance` respect the E-stop *and* be honest about failure (goal result says aborted, not succeeded).
- Sketch (paper): which of your robot's future functions are topics vs. services vs. actions? Bring it — week 4 reuses it.

## Stretch goals
- QoS: make telemetry `best_effory`→`best_effort` with `depth: 1` and discuss when you'd want that on real sensors.
- Write a tiny `test_fake_base.py` using `launch_testing` (or plain pytest + `rclpy`) — CI for robots starts here.

## Troubleshooting
| Symptom | Fix |
|---|---|
| Interface not found after adding | Rebuild `my_bots_interfaces` first, then dependents; `colcon build` at workspace root rebuilds in dependency order |
| Action goal stuck "accepted" | You forgot to call `succeed()`/`abort()`, or forgot to `rclpy.spin()` the server (use a `MultiThreadedExecutor` if goal + service handlers block each other) |
| Param set rejected | You didn't `declare_parameter()` it in code |
| Everything hangs on service call | Client spins waiting while your callback also spins — use callback groups or a multithreaded executor |

## References
- Custom interfaces: https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html
- Actions (client & server, Python): https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Writing-an-Action-Server-Server/Server.html
- Launch: https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Creating-Launch-Files.html
