# Lab 5 — Sensing the World: IMU Fusion, EKF, Camera + OpenCV

> Week 5 of 8 · 2–3 h · *From "the robot thinks it's here" to "the robot knows where it is (better)"*

## Goals
- Add the IMU (serial or micro-ROS from your MCU).
- Fuse wheel odometry + IMU with `robot_localization` (EKF) → `/odometry/filtered`.
- Publish and process camera images: `cv_bridge` + OpenCV blob/line detection node with detections published as messages and visualized in RViz.
- Quantify: does fusion actually beat raw wheel odometry? (Spoiler: your week-4 drift table says yes.)

## Concepts recap (45 min)
- Why encoders drift: wheel slip, floor, integer math — error grows without bound; heading error is the killer (it multiplies position error by distance).
- IMU gives angular rate/heading (drifts slowly, but doesn't slip). Wheel odom gives translation (good short-term). **EKF** = principled way to say "trust each source where it's good." We configure `robot_localization`, not implement a filter — know what the YAML means.
- Cameras in ROS 2: `image_transport`, `cv_bridge`, `sensor_msgs/Image` → NumPy → OpenCV. QoS: images are big; `best_effort` + `depth 1` is normal.
- Camera calibration exists (intrinsics matter for week 7's "where is the object"); today we work in pixels and defer depth to stretch.

## Part 1 — IMU bring-up (40 min)
- Wire IMU to MCU (I²C) → extend firmware to publish `sensor_msgs/Imu` (`/imu/data`) at 50 Hz: orientation (if the chip fuses it), angular velocity (must), linear acceleration (optional).
- Calibrate: stationary robot → measure gyro/accel bias; zero it in firmware or in a startup script. **Verify axes match ROS conventions** (REP-103: x forward, y left, z up; right-handed) — get this wrong and the EKF will fight you.
- Quick check: `ros2 topic echo /imu/data --field angular_velocity.z`, rotate the robot by hand, expect a pulse then back to ~0.

## Part 2 — EKF fusion with robot_localization (40 min)
Mentors provide `ekf.yaml` to adapt:
```yaml
ekf_node:
  ros__parameters:
    frequency: 30.0
    two_d_mode: true
    odom0: /odom              # wheel odometry from week 4
    odom0_config: [true, true, false,   # x, y, z
                   false, false, false, # roll pitch yaw
                   true, true, true,    # vx vy vz
                   false, false, true]  # vroll vpitch vyaw
    imu0: /imu/data
    imu0_config: [false, false, false,
                  true, true, true,     # orientation
                  false, false, false,
                  true, true, true,     # angular rates
                  false, false, false]  # accel: usually off for indoor ground robots
    publish_tf: true          # becomes the authoritative odom->base_link
```
- Run it; remap your week-4 TF broadcaster off (only the EKF should publish `odom → base_link` now — two publishers = classic corruption; make it a launch-file switch).
- **The demo**: push the robot around by hand in RViz; rotate it in place; watch the filtered trail vs. `odom` raw (publish both, different alpha).

## Part 3 — Camera + OpenCV detection node (60 min)
- Pi camera or USB webcam on the Pi; `v4l2_camera` / `camera_ros` (or `rpicam` node) → `/image_raw` (compress or reduce resolution to 640×480 for WiFi budget).
- Node `blob_detector` (runs on the Pi, or on a laptop — **that's allowed and encouraged**: `ros2` network makes location irrelevant; mentors discuss CPU offloading):
  - `cv_bridge` → OpenCV → HSV threshold on a target color (tape an orange cup to a chair) → moments/contour → centroid + area.
  - Publish a custom msg (extend week-2 interfaces: `Detection2DLite {header, uint32 cx, cy, area, bool visible}`) at camera rate.
  - Debug view: `cv2.imshow` is banned on headless Pi — publish a debug image topic instead and view in RViz (Image display) or Foxglove.
- Use it: simple **visual servo** — small node turning detection into `/cmd_vel`: target left of center → turn left; area too small → creep forward; nothing visible → spin slowly to search. (Reuse your wall-follower's P-controller instincts.)

## Checkpoint (show a mentor)
1. Hand-push test: `/odometry/filtered` trail visibly saner than raw `/odom` through a rotation.
2. `blob_detector` publishes detections ≥ 15 Hz; robot visually servos toward the orange target and stops at ~0.5 m.
3. Answer: why did we turn `two_d_mode: true` on, and what breaks if the EKF and week-4 node both publish `odom → base_link`?

## Homework (≤ 2 h, team)
- **Line follower**: tape a course on the club floor; centroid-error P(D) controller on the camera node → `cmd_vel`. Beat the mentor reference lap time (or at least finish).
- Re-run the week-4 drift box experiment with the EKF active; append the table to your README.

## Stretch goals
- Add camera intrinsics + TF of the camera frame; project your detection into a bearing angle (needed for week 7 map-relative goals).
- Replace HSV blob with a simple motion detector (frame differencing): "the robot notices when someone walks past."

## Troubleshooting
| Symptom | Fix |
|---|---|
| EKF output jumps/oscillates | Two TF publishers fighting (see Part 2), or IMU axes wrong, or noise covariance too optimistic in YAML |
| IMU orientation never settles | Chip's magnetometer near motors/metal — move it, or fuse only gyro |
| Image topic visible on Pi, not laptop | Bandwidth: drop resolution/fps, or use `image_transport republish` compressed |
| Blob detection flickers | HSV range too tight (lighting!) — widen, or morphological open/close; log the threshold mask as a debug image |
| Visual servo orbits instead of approaching | Sign error on angular command; or P gain too high → oscillation → average centroid over 3 frames |

## References
- robot_localization config guide: https://docs.ros.org/en/jazzy/p/robot_localization/
- REP-103 units & axis conventions: https://www.ros.org/reps/rep-0103.html
- cv_bridge + image pipeline tutorials: https://docs.ros.org/en/jazzy/Tutorials.html (Intermediate → Image pipeline)
- OpenCV Python docs: https://docs.opencv.org/master/
