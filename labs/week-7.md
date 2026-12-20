# Lab 7 — Intelligence & Integration: AI Perception, Web Dashboard, Multi-Robot

> Week 7 of 8 · 2–3 h · *The distributed-systems payoff week*

## Goals
Pick **one primary track** now (capstone-dependent), stretch into a second if time allows. All three end with something real moving on a real robot.

- **Track A — AI perception:** object detection (person/cup/...) as a ROS 2 node, feeding behavior.
- **Track B — External systems:** live web dashboard via rosbridge — see the robot, send it goals, from a phone browser.
- **Track C — Multi-robot:** two robots on one network, namespaced, leader-follower coordination.

The connecting idea (say it out loud): **ROS 2's network transparency is the integration layer.** AI inference on a laptop, motors on the Pi, a browser on a phone — all just nodes on topics. No bespoke networking code.

## Concepts recap (45 min)
- Edge vs. offload inference: Pi-class CPUs do small models at modest rates; your laptop GPU/CPU is 30 cm away over WiFi — use it. Latency & bandwidth numbers to design against.
- Detection models as ROS nodes: image in → `vision_msgs/Detection2DArray` out (bounding boxes + labels + confidence); why standard messages beat custom here.
- Optional AI track (demo + pointers): LLM/voice interface pattern — speech → text → LLM **tool-call** returning structured JSON ("go to", "follow", "stop") → `nav2_simple_commander` / your services. The contract (JSON schema + tool definitions) is the engineering; the model is off-the-shelf.
- rosbridge: websocket ↔ ROS topics/services/actions, JSON on the wire, roslibjs on the page. (Security note: it trusts the network — club LAN only, never port-forward.)
- Multi-robot: **namespaces** (`/robot1/cmd_vel`, `/robot2/scan`...), one shared `ROS_DOMAIN_ID`, per-robot TF prefixes, and the coordination pattern vocabulary: leader-follower, market/bid, blackboard.

## Track A — Object detection on the robot (recommended for most capstones)
1. Mentors provide a pretrained SSD-MobileNet/YOLO-fast model (ONNX or TFLite) + a `detector_node` skeleton.
2. Run it **on a laptop** subscribed to the robot's `/image_raw` (compressed) — detection node publishes `vision_msgs/Detection2DArray` with the `header` passed through (frame = camera frame!).
3. Behavior: pick a class (e.g., `person`); fuse with TF — transform the detection's bearing into `base_link` (week-5 stretch, now mandatory-ish) → either (a) visual-follow at fixed distance (area ≈ distance proxy is fine today), or (b) `nav2_simple_commander: goToPose` in front of the detected object if you have a map.
4. Ethics minute (mentors, 5 min): person detection on a club robot — consent, recording, why we log detections-not-images by default.

## Track B — Web dashboard
1. `ros2 launch rosbridge_server rosbridge_websocket_launch.xml`
2. Mentors provide `dashboard.html` (roslibjs from CDN): live map + robot pose (subscribe `/map`, TF via `tf2_web_republisher` or pose topic), camera stream (compressed image → base64 `<img>`), three buttons (`/goto` custom service bridging to `goToPose`), a battery widget.
3. Open on a phone on club WiFi; drive-by-goal. Add one feature of your own: e.g., an "E-stop" big red button calling your week-2 service, or a log panel of `Detection` events (bridge with Track A teams).

## Track C — Multi-robot
1. Re-namespace a second robot's stack (`robot2`), both on one domain; verify cross-visibility (`/robot1/odom` seen by robot2 — it is, that's the point).
2. Leader-follower: follower subscribes leader's `/robot1/odom`, computes separation & bearing error, P-controllers → `/robot2/cmd_vel`. Maintain 1 m trail, wheels-up test first, then floor at low speed.
3. Stretch: swap odom for map-frame poses (both localized on a shared map) — now formation keeping works in corridors.

## Checkpoint (show a mentor)
One track, fully working on real hardware: A = robot follows/approaches a detected class; B = dashboard shows pose + camera and successfully sends a goal + your added feature; C = stable 60 s trail at 0.15 m/s, one commanded formation change.

## Homework (≤ 2 h — this is the real assignment)
**Capstone spec, final version, due before week 8** (mentors review within 48 h):
goal (one sentence), demo script (what the audience sees), architecture diagram (nodes/topics/services — you have the vocabulary now), division of labor, top-3 risks with mitigations, hardware needs from the club cupboard. The rubric rewards *realistic* scope: small working thing > ambitious slideware.

## Stretch goals
- Track A: log detections with timestamps to a CSV on the Pi; graph detection rate vs. distance.
- Track B: add a "mission" button — waypoint patrol from your week-6 file, triggered from the phone.
- Track C: three robots; leader publishes a "formation slot" array, each follower claims a slot (bid or index).

## Troubleshooting
| Symptom | Fix |
|---|---|
| Detection node gets no frames on laptop | Compressed transport mismatch — subscribe to the compressed topic, or `image_transport republish` |
| Boxes in the wrong place on screen | Camera intrinsics/pixel convention; check you're not flipping width/height |
| rosbridge page connects, nothing shows | Topic QoS mismatch (image = best_effort vs rosbridge default) — set QoS overrides in rosbridge/`roslibjs` |
| Second robot's topics collide | Namespace *everything* (launch `PushRosNamespace`, TF `frame_prefix`), one thing at a time; `ros2 topic list` is your friend |
| Follower oscillates | Classic P-too-high; add D (derivative on error) or rate-limit command changes; wheels-up first |
| Inference too slow on Pi | That's expected — move the node to a laptop, or halve resolution, or use a smaller model; measure before you optimize |

## References
- rosbridge + roslibjs: https://github.com/RobotWebTools/rosbridge_suite
- `vision_msgs`: https://github.com/ros-perception/vision_msgs
- Nav2 Python API (`nav2_simple_commander`): https://docs.nav2.org/
- Multi-robot namespacing patterns: Nav2 docs → "Multiple robots" pages
