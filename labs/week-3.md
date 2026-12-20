# Lab 3 — Robots Are Geometry: URDF, TF2, Gazebo, RViz2

> Week 3 of 8 · 2–3 h · *A simulated diff-drive robot you can see, steer, and (briefly) crash*

## Goals
- Understand coordinate frames and the TF tree: `map → odom → base_link → laser`.
- Run a diff-drive robot in Gazebo Harmonic, bridged to ROS 2.
- Drive it with a keyboard, watch `/scan` in RViz2, and write your first **behavior**: a wall follower.
- Audit your real robot against the hardware BOM (gap-fill shopping list due).

## Why this lab matters
Every interesting robot capability — navigation, manipulation, "where is the thing I see?" — is a coordinate-frame question. TF2 is the library that answers "what is the transform from the laser's frame to the robot's base, *right now*?" Also: weeks 4–6 will hurt much less if the sim version of your robot already drives.

## Concepts recap (45 min)
- Frames & the TF tree; why `odom` and `map` are different (drift vs. corrected).
- URDF: links, joints; `robot_state_publisher` turns joint states into TF.
- Gazebo Harmonic + `ros_gz_bridge` (twist in, scan/odometry out); `use_sim_time`.
- Control loop anatomy for the wall follower: read → decide → publish (their algorithms course, wearing wheels).

## Part 0 — Instructor-provided sim package (10 min)
Mentors provide `course_diffbot_sim` (a git repo): a two-wheel + caster robot with a 2D LiDAR, ready for Jazzy + Gazebo Harmonic.
```bash
cd ~/ros2_course/src && git clone <course-diffbot-sim-url>
cd ~/ros2_course && rosdep install --from-paths src --ignore-src -y
colcon build
```
> If the club's robots differ (they do), note every parameter you'd change — you'll repeat this bring-up on the real robot next week.

## Part 1 — Drive the sim (30 min)
```bash
ros2 launch course_diffbot_sim sim.launch.py          # Gazebo + bridge + robot_state_publisher
ros2 run rviz2 rviz2                                  # add: TF, LaserScan, RobotModel
ros2 run teleop_twist_keyboard teleop_twist_keyboard   # focus this terminal; drive
```
In RViz2: enable TF, see the frames move? `base_link` vs `laser`. Then:
```bash
ros2 run tf2_ros tf2_echo odom base_link
ros2 topic hz /scan
```
Try `ros2 topic hz /cmd_vel` while driving — who publishes when you don't press keys? (Nobody. Navigation stacks fix that in week 6.)

## Part 2 — Read the laser, write a wall follower (60–90 min)
Node `wall_follower` in `bot_core`:
- Subscribe `/scan` (`sensor_msgs/LaserScan`). Handle the data honestly: `inf`/`NaN` values, angle ranges.
- Strategy (start simple): maintain distance `d` to the right wall using a proportional controller on the forward sector and side sector; publish `Twist` on `/cmd_vel`.
- Tune: pick `d = 0.5 m`, cap linear speed 0.3 m/s, angular 1.0 rad/s. The robot should lap the Gazebo "willow garage"-ish test world (mentors provide the world file) without touching anything.

Skeleton for the control core:
```python
def scan_cb(self, msg: LaserScan):
    right = min(non_inf(msg.ranges[270-15 : 270+15]))   # helper: your job
    front = min(non_inf(msg.ranges[-20:] + msg.ranges[:20]))
    cmd = Twist()
    cmd.linear.x = 0.25 if front > 0.7 else 0.0
    cmd.angular.z = 1.5 * (0.5 - right)                  # P-controller toward d=0.5
    self.pub.publish(cmd)
```

## Part 3 — TF listener (20 min)
Add to `wall_follower` (or a `frame_probe` node): look up `laser → base_link` with a `tf2_ros.Buffer` + `TransformListener`; print the translation once a second. Then compute, on paper and in code, where a scan hit at 1.2 m in front of the laser lands **in `base_link`**. This exact computation is how week 7 turns "pixel in image" into "place on the map."

## Part 4 — Real-robot audit (15 min, homework output)
Team checklist against the syllabus BOM: encoders present? IMU? LiDAR or depth cam? Camera? E-stop wired? Battery + buck rated? Produce the gap-fill shopping list and a photo of the robot's current state for the mentors.

## Checkpoint (show a mentor)
1. Wall follower completes one clean lap (no contact) in the test world.
2. `frame_probe` prints the laser→base_link transform; you can explain the numbers physically.
3. Robot audit + shopping list submitted.

## Homework (≤ 2 h)
- Raise `linear.x` until it *does* hit something; write 3 sentences on where the loop's stability broke (rate? P gain? scan latency?).
- Pre-read week 4's micro-ROS section and flash **nothing** yet — just confirm your team's MCU type and driver board.

## Stretch goals
- Replace the P-controller with a PD or a "follow the corridor centerline" strategy; compare lap smoothness.
- Record a `ros2 bag` of `/scan` + `/cmd_vel` and replay it against your node (testing without the sim).

## Troubleshooting
| Symptom | Fix |
|---|---|
| Gazebo window black / crashes | Check 3D acceleration (`glxinfo \| grep render`); try `MESA_GL_VERSION_OVERRIDE=4.2`; on weak GPUs run headless `gz sim -s` and use RViz only |
| Robot doesn't move | Is the bridge running (`ros2 topic echo /cmd_vel` shows data but wheels don't)? Check the bridge topic mapping; check you're publishing on the bridged side |
| RViz shows nothing at laser position | Fixed frame set to `map` but no `map`→anything exists yet — set Fixed Frame to `odom` or `base_link` |
| `use_sim_time` confusion | Everything in sim must have `use_sim_time:=true` — including your `wall_follower` node |

## References
- tf2 tutorials: https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html
- Gazebo + ROS 2 integration: https://gazebosim.org/docs/latest/ros2_integration/
- Articulated Robotics, "Getting Ready to Build Robots with ROS" (sim episodes) — https://www.youtube.com/@articulatedrobotics
