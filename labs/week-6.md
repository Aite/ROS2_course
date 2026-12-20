# Lab 6 — Autonomy: SLAM + Nav2

> Week 6 of 8 · 2–3 h (+overflow) · *Robot, map the room; robot, go there; robot, don't hit the chair*

## Goals
- Build a map of the club room with `slam_toolbox` (LiDAR teams) or depth-camera pseudo-LiDAR (fallback), or in Gazebo (last resort — still learn the *concepts* hands-on).
- Configure and tune Nav2 for **your** robot: costmaps, planners, controllers, behavior tree basics.
- Autonomously navigate a 2-waypoint patrol; handle an obstacle placed mid-route.

## Why this lab matters
Everything so far (odom, TF, EKF, cmd_vel, sensors) exists to feed this: **SLAM** answers "where am I / what's around me," Nav2 answers "get there without dying." This is the stack that ships on commercial robots — you're now operating industry-standard software, mostly by *configuration*, and the skill is knowing which knob does what.

## Concepts recap (45 min)
- SLAM = simultaneous localization (in the map) and mapping (building it while moving). Why it's a chicken-and-egg; loop closure; `slam_toolbox` online async mode.
- Nav2 anatomy: BT navigator (behavior tree = mission logic) → planner (global route) → controller (local tracking) → costmaps (global: "world knowledge"; local: "don't hit things now"). Map → `map_server`, pose → AMCL (`map → odom` TF — the layer we've been missing).
- Your TF tree, complete at last: `map →(AMCL)→ odom →(EKF)→ base_link →(URDF/firmware)→ sensors`.
- Nav2 params: the 20% of YAML that matters — frames, topics, robot footprint, speed limits, costmap sizes, inflation radius.

## Part 1 — Map the room (40 min)
```bash
# Pi: robot stack (base_driver, EKF, lidar/driver, scan topic remapped to /scan)
# Laptop:
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=false
ros2 run rviz2 rviz2 -d /opt/ros/jazzy/share/nav2_bringup/rviz/nav2_default_view.rviz
ros2 run teleop_twist_keyboard teleop_twist_keyboard   # drive SLOWLY, loop the room twice
```
- Good mapping hygiene: slow (< 0.3 m/s), revisit loops, end where you started.
- Save: `ros2 run nav2_map_server map_saver_cli -f ~/maps/club_room` → `.pgm` + `.yaml`.

**No-LiDAR fallback (teams without a rangefinder):** depth camera + `depthimage_to_laserscan` → `/scan`, same commands. **No-depth-camera fallback:** mentors' shared LiDAR (one per team, 20 min slots), else map the Gazebo world and configure Nav2 in sim — bring the real robot online at the club's next open session.

## Part 2 — Nav2 bring-up on your robot (60 min)
Mentors provide `nav2_params.yaml` template with `TODO` markers — teams must fill:
- `robot_radius` (or footprint polygon) — measure the robot, add 2 cm.
- Topics: `/scan`, `/odom` (or `/odometry/filtered` — be consistent with what your EKF publishes), `/cmd_vel`.
- Speed caps: start at 0.25 m/s, 0.5 rad/s. Earn faster.
- Costmaps: `inflation_radius` ≈ 1.5× robot radius; local costmap 3×3 m at 5 cm/px.

```bash
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=false \
     params_file:=./nav2_params.yaml map:=~/maps/club_room.yaml
# RViz: set initial pose (2D Pose Estimate), then Nav2 Goal / Nav2 Waypoints
```

## Part 3 — Patrol (30 min)
Two-waypoint patrol via RViz waypoint tool or a tiny client node:
```python
# waypoint_patrol.py — action client to nav2_waypoint_follower
from nav2_msgs.action import FollowWaypoints
# waypoints: [PoseStamped(club door), PoseStamped(mentor desk)] in map frame
```
Run it three times. Then the mentor quietly puts a chair in the path — the local costmap must handle it (replan, not collision).

## Checkpoint (show a mentor)
1. Saved map loads; AMCL localizes (nudge the robot; the cloud snaps back).
2. Autonomous goal reached, including one around the surprise obstacle.
3. Explain, pointing at live RViz: global costmap vs local costmap vs inflation, and who publishes each TF in the full tree.

## Homework (≤ 2 h, team)
- Tune to a *stable* 0.5 m/s patrol; record what you changed and one failure you caused.
- **Capstone spec v0** (start now, formal next week): one page — goal, rough architecture (reuse tonight's diagrams), who does what.
- 5-line incident report: one thing that confused the robot and your theory why.

## Stretch goals
- Add a keepout zone in the map YAML (tape "no-go" region) — robot routes around it.
- Behavior tree surgery: duplicate the default BT XML, reorder a recovery (spin before backup), load it, observe the difference in a stuck-robot test.
- Explore `nav2_simple_commander` (Python API) — the usual bridge between "AI decision" and "navigate" in week 7 and capstones.

## Troubleshooting
| Symptom | Fix |
|---|---|
| Map is smeared / walls ghosted | Too fast while mapping; bad wheel constants; LiDAR TF wrong (scan frame not in tree) |
| AMCL pose jumps / lost | Initial pose never set; scan mismatch (mirrored scan, inverted angles); enlarge particles or resample interval |
| Robot plans but won't move | Controller frequency alive? costmap inflated over robot (footprint too small/large); speed cap 0; check Nav2 "lifecycle" nodes are Active (RViz panel) |
| Paths hug obstacles | Increase `inflation_radius`; decrease controller `xy_goal_tolerance` only if needed (trade: overshoot) |
| Everything frozen in real life | `use_sim_time` left `true` somewhere — check *every* node (week-3 note) |
| Robot "vibrates" in place | Oscillating controller: lower accel limits, raise controller frequency, check `/odom` noise |

## References
- Nav2 docs + default params walkthrough: https://docs.nav2.org/
- slam_toolbox: https://github.com/SteveMacenski/slam_toolbox (ROS 2 branch docs)
- Nav2 "Navigation2 Setups" tutorials: https://docs.nav2.org/tutorials/index.html
