# Hardware Verification Checklist

> **Purpose:** verify what the club actually has *before* the course starts, so missing items can be bought, borrowed, or planned around. Week 3's homework sends students auditing their robot against this list — mentors should already know the answers by then.
>
> **How to use:** print one copy per robot (Part B) and one club-shared copy (Parts A, C, D). Tick exactly one option per group (alternatives are grouped — you need *one* from each group, not all). Keep in sync with the BOM in `syllabus.md` §8.
>
> **Impact levels:** 🔴 without it, core labs/checkpoints are skipped or the whole course shifts to simulation · 🟡 a week or a track degrades, workaround exists · 🟢 convenience only

---

## A. Per-student (verify at signup)

### A1. Laptop — 🔴
- [ ] x86_64, ≥8 GB RAM, 30 GB free, installs Ubuntu 24.04 natively (dual-boot OK) — **recommended**
- [ ] 16 GB RAM — needed for comfortable Gazebo (16 GB = fewer sim hiccups in week 3)
- [ ] Weak/no GPU — workable: run Gazebo headless + RViz only (week 3 troubleshooting table)
- [ ] VM / WSL2 only — acceptable weeks 1–3 (simulation), **cannot do hardware weeks 4+**; pair student with a native-Ubuntu teammate

**If missing (no laptop at all):** student can't complete the course; club spare laptop or pairing required.

---

## B. Per-robot — repeat for every robot (teams of 2–3)

### B1. Companion computer (the robot's brain) — 🔴
- [ ] Raspberry Pi 4 (4 GB+) — **recommended**
- [ ] Raspberry Pi 5 — best, watch power budget (5 V/5 A)
- [ ] Raspberry Pi 3B+ — works but tight with camera + nodes
- [ ] Other SBC (Orange Pi, Jetson…) — only if the club already runs ROS 2 on it; otherwise don't buy new
- [ ] None — degraded mode: run everything on a student laptop tethered to the robot by USB. Weeks 4–6 still function, but the "companion computer" learning goal is lost and WiFi autonomy demos become awkward

### B2. Microcontroller (real-time motor/sensor IO) — 🟡 (see "None" line)
- [ ] ESP32 (dev board) — **recommended**: cheap, fast, best micro-ROS support (Track A, week 4)
- [ ] Arduino Nano / Mega / Uno class — Track B (plain serial protocol) in week 4
- [ ] None — alternative: a motor-driver HAT sitting directly on the Pi's GPIO. Course still runs, but micro-ROS/serial-bridge lab content (week 4 Track A/B) is skipped

### B3. Drive motors **with encoders** — 🔴 (single most critical robot part)
- [ ] DC gearmotors with built-in magnetic/hall encoders (e.g., N20 or 37 mm gearmotors) — **recommended**
- [ ] Separate encoder discs/kits mounted on existing motors — fine if ticks are clean
- [ ] Encoders missing → **odometry is impossible**: week 4 checkpoint fails, week 5 fusion has nothing to fuse, weeks 6–7 move to simulation. Buy or retrofit before anything else

### B4. Motor driver — 🔴
- [ ] TB6612FNG / DRV8833 — small robots (up to ~1.2 A/phase) — **recommended**
- [ ] BTS7960 — bigger motors, higher current
- [ ] L298N — legacy, works but lossy/hot; acceptable if already owned
- [ ] Must match motor stall current with margin; check the robot's existing board

### B5. Chassis, wheels, caster — 🔴
- [ ] Any stable 2-wheel + caster (or 4-wheel skid — note: skid-steer odometry is noisier) platform with room to mount Pi + MCU + battery + sensors

### B6. Power — 🔴 (brownouts masquerade as software bugs)
- [ ] Battery: 2S–3S Li-ion/LiPo **with BMS** (or protected pack) sized for ≥1 h runtime
- [ ] 5 V buck converter ≥3 A (≥5 A if Pi 5) from battery to Pi — separate rail for motors
- [ ] Fuse + holder on the battery lead (sized to the wiring)
- [ ] **E-stop: normally-closed mushroom button in the motor power path** — mandatory before week 4, no exceptions
- [ ] Bench supply 5 V/5 A for wheels-up development (saves batteries during bring-up)
- [ ] Charger matching the battery chemistry

### B7. IMU — 🟡 (needed for week 5's fusion checkpoint)
- [ ] MPU-6050 (6-DOF, I²C) — cheapest, fine
- [ ] MPU-9250 / ICM-20948 (9-DOF) — better heading
- [ ] BNO055 — best for this course (on-chip fusion → clean orientation) but pricier
- [ ] None → week 5 runs on wheel odometry only: skip the EKF part and its checkpoint; week 6 still works (AMCL corrects heading from scans, just less robustly)

### B8. Camera — 🟡 (weeks 5 & 7 Track A)
- [ ] Pi Camera Module 3 (CSI) — **recommended**
- [ ] Any USB webcam (640×480 is enough) — equally fine
- [ ] Pi Camera v1/v2 (CSI) — fine
- [ ] None → skip week 5 blob detection + visual servo, week 7 Track A (AI detection); students take Track B/C instead. Week 5 checkpoint 2 and the line-following homework are skipped

### B9. Cables & storage (per robot) — 🟡
- [ ] 32 GB+ **A2-class** microSD (cheap slow cards cause mysterious Pi pain)
- [ ] USB data cable MCU↔Pi + short USB-UART adapter (for rescue flashing)
- [ ] Jumper wires, Duont connectors, zip ties, double-sided tape

---

## C. Club-shared

### C1. Rangefinder — 🔴 *for week 6 on real hardware* (the only sensor that can be shared 1 : 2–3 teams)
Pick per robot if budget allows; sharing with 20-min slots also works:
- [ ] RPLidar A1M8 — **recommended** (cheap, well-supported `rplidar_ros`)
- [ ] RPLidar C1 — newer, also good
- [ ] Depth camera instead: Orbbec Astra / Realsense D435 → pseudo-LiDAR via `depthimage_to_laserscan` (also unlocks proper week-7 depth stretch goals)
- [ ] None → week 6 (SLAM + Nav2) and week 7 Track A's "navigate to detected object" run **in Gazebo only**; all other weeks unaffected. This is the accepted fallback, not a disaster — but it does skip the course's flagship real-robot week

### C2. Networking — 🔴 for the distributed-robot magic (weeks 4+)
- [ ] Club WiFi that passes the **multicast/DDS discovery test** (two laptops, `ROS_DOMAIN_ID` matched, topics visible) — test the actual room before week 4
- [ ] Fallback 1: phone hotspot (usually allows multicast)
- [ ] Fallback 2: small ethernet switch + cables (bulletproof for demo day)

### C3. Tools & spares
- [ ] Multimeter (measure voltage under motor load in week 4)
- [ ] Soldering iron + solder, wire strippers, crimpers, heat-shrink
- [ ] Calipers (wheel diameter & track width → odometry constants)
- [ ] Spare: fuses, microSD cards (pre-flashed "golden image"), USB-UART adapters, one spare encoder set and motor, dupont wires
- [ ] Wheels-up test stand per team (anything that lifts drive wheels off the table — a box works)

### C4. Second robot (any state) — 🟡 enables week 7 Track C
- [ ] A second working robot (even a minimal one — encoder odom is enough for leader-follower)
- [ ] None → skip Track C (multi-robot); capstones stay single-robot. Track A/B unaffected

---

## D. Venue (all sessions; critical week 8)

- [ ] Projector + HDMI, timer, whiteboard
- [ ] Demo-day extras: charged spare battery per robot, camera for the demo reel, printed scoring sheets

---

## Impact map — what gets skipped when something is missing

| Missing | Consequence (what exactly is skipped/degraded) |
|---|---|
| Native-Ubuntu laptop | Student limited to weeks 1–3 solo; paired for 4+ |
| Encoders (B3) | 🔴 Real-robot odometry dies: w4 checkpoint, w5 fusion, w6 Nav2 → all simulation |
| Companion computer (B1) | Robot tethered to a laptop; companion-computer goal lost |
| MCU (B2) | micro-ROS / serial-bridge content skipped (motor HAT on Pi instead) |
| IMU (B7) | w5 EKF checkpoint skipped; w6 still works, less robustly |
| Camera (B8) | w5 visual servo + line-following HW, w7 Track A skipped → take Track B/C |
| Rangefinder (C1) | w6 SLAM/Nav2 + w7 "nav to detected object" in **Gazebo only** |
| Second robot (C4) | w7 Track C (multi-robot) skipped; single-robot capstones |
| Multicast-capable network (C2) | 🔴 All cross-machine magic (w4+) broken until hotspot/switch deployed |
| E-stop / fuse (B6) | Motors do not spin — no week 4. Not negotiable |

## Minimum viable setups

- **Full course:** everything above, LiDAR shared 1 : 2–3 teams is fine.
- **Lean but real:** all 🔴 groups + IMU + camera; no LiDAR → week 6 in sim. This is the floor for "students program a real autonomous robot".
- **Absolute floor (simulation-only):** laptops only — weeks 1–3 fully, weeks 4–7 in Gazebo; hardware weeks become demos on the mentors' one golden robot. The course still teaches ROS 2 well but fails the "program an actual robot" goal.

## Shopping priority (if budget arrives, in order of impact)

1. Wheel encoders / encoder-equipped motors for every robot (unlocks w4–6)
2. E-stop buttons + fuses + bucks (safety + reliability, cheap)
3. One camera per robot (unlocks w5 + w7 Track A)
4. One RPLidar A1/C1 per 2–3 teams (unlocks real-robot w6 — the flagship week)
5. IMU per robot (w5 fusion quality)
6. Second robot in any form (w7 Track C + richer capstones)
7. A2 microSD spares + pre-flashed golden image (reliability)
