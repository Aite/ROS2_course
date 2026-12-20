# Lab 1 — Install Fest & First Nodes

> Week 1 of 8 · 2–3 h · *From "what is ROS" to "my two nodes are talking"*

## Goals
- Every laptop runs Ubuntu 24.04 + ROS 2 Jazzy + colcon (the fast path: you did the pre-course homework).
- Everyone has said the words *node*, *topic*, *publish*, *subscribe* while pointing at real terminal output.
- Each student writes and builds their first package: a publisher and a subscriber in Python.

## You need
- Laptop with Ubuntu 24.04 installed (native or dual-boot; VM/WSL2 OK **this week only**)
- ~30 GB free disk, battery charger

## Concepts recap (mentor does this live, 45 min)
- ROS 2 = a way to build a robot program as **many small programs (nodes)** that exchange **messages on named topics**, discovered automatically over the network (DDS). Contrast with one big Arduino `loop()`.
- The mental model for this course: laptop + Pi + MCU = one distributed system (draw the syllabus diagram on the board).
- Tour of the tools we'll use all course: `ros2 run`, `ros2 node`, `ros2 topic`, RViz2.

## Part 0 — Fast path / rescue (20 min)
If you completed the pre-course homework, skip to Part 2 and help a neighbor — helping counts toward your grade.

1. Install ROS 2 Jazzy Desktop per the official guide: https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install.html
   ```bash
   sudo apt install ros-jazzy-desktop
   sudo apt install python3-colcon-common-extensions python3-rosdep python3-vcstool
   echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc && source ~/.bashrc
   ```
2. Sanity check:
   ```bash
   ros2 doctor --report    # expect no errors (warnings are usually fine)
   ```
3. In two terminals:
   ```bash
   ros2 run demo_nodes_py talker      # terminal 1
   ros2 run demo_nodes_py listener    # terminal 2
   ```
   You should see messages flowing. **Leave these running.**

## Part 1 — X-ray the demo (20 min)
With talker/listener still running, in a third terminal:
```bash
ros2 node list
ros2 topic list
ros2 topic info /chatter
ros2 topic echo /chatter          # Ctrl-C to stop
ros2 topic hz /chatter            # what rate? why that rate?
```
Then pull the network thread (the point of ROS 2):
- Kill the listener on your machine. Ask a neighbor for their ROS domain (must match: `echo $ROS_DOMAIN_ID`, default 0). Run `ros2 run demo_nodes_py listener` on YOUR machine — it hears THEIR talker over WiFi. That's DDS discovery. This is how your laptop will drive the robot in week 4.

## Part 2 — Your first package (60–90 min)
Build a package `my_first_bots` with two nodes:

1. Create and build:
   ```bash
   mkdir -p ~/ros2_course/src && cd ~/ros2_course
   ros2 pkg create my_first_bots --build-type ament_python
   colcon build --packages-select my_first_bots
   source install/setup.bash    # add: echo "source ~/ros2_course/install/setup.bash" >> ~/.bashrc
   ```
2. Node A — `telemetry_pub`: publishes `String` messages on `/bot_telemetry` at 1 Hz: `"uptime=42s battery=87%"` (invent plausible values; track real uptime with `time`).
3. Node B — `telemetry_sub`: subscribes and logs each message with a timestamp delta vs. the message's own stamp.
4. Register both in `setup.py` entry points, rebuild, and run in two terminals. Verify with `ros2 topic echo /bot_telemetry`.

Skeleton to start from (mentor projects this on screen):

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class TelemetryPub(Node):
    def __init__(self):
        super().__init__('telemetry_pub')
        self.pub = self.create_publisher(String, 'bot_telemetry', 10)
        self.t0 = self.get_clock().now()
        self.timer = self.create_timer(1.0, self.tick)

    def tick(self):
        msg = String()
        msg.data = f'uptime={int((self.get_clock().now()-self.t0).nanoseconds/1e9)}s battery=87%'
        self.pub.publish(msg)

def main():
    rclpy.init()
    rclpy.spin(TelemetryPub())

if __name__ == '__main__':
    main()
```

## Checkpoint (show a mentor)
1. `ros2 topic echo /bot_telemetry` shows your messages at ~1 Hz (`ros2 topic hz` agrees).
2. `ros2 node info /telemetry_pub` shows the publisher.
3. Answer: *what happens to the subscriber if the publisher dies? And vice versa?* (Try it.)

## Homework (≤ 2 h)
- Add a second publisher to the **same topic** from a second node; describe what the subscriber sees and why.
- Stamp your messages properly: switch `String` → `std_msgs/Header`-carrying type or note the limitation (we fix this with custom messages next week).
- Read: official tutorials *Beginner: CLI Tools → Beginner: Client Libraries* (Python) — https://docs.ros.org/en/jazzy/Tutorials.html

## Stretch goals
- Publish `geometry_msgs/Twist` on `/cmd_vel` and note (for later weeks) that this exact topic will drive your real robot.
- Log your telemetry to a file with `ros2 bag record /bot_telemetry` and play it back.

## Troubleshooting
| Symptom | Fix |
|---|---|
| `ros2: command not found` | `source /opt/ros/jazzy/setup.bash` (and add to `~/.bashrc`) |
| Package builds but `ros2 run` can't find it | You forgot to source `~/ros2_course/install/setup.bash` in that terminal |
| Changed code, nothing new happens | `colcon build` again **and** re-source; open a fresh terminal if unsure |
| Neighbor's topics don't appear | Different `ROS_DOMAIN_ID`, or club WiFi blocking multicast (tell a mentor — we need this fixed before week 4) |

## References
- Install: https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install.html
- Writing your first pub/sub: https://docs.ros.org/en/jazzy/Tutorials.html
