# Lab 8 — Capstone Demo Day

> Week 8 of 8 · full session · *Show the thing. Say what broke. Earn the badge.*

## Format

| Time | What |
|---|---|
| 0:00–0:20 | Production concerns — the "now what" mini-lecture (below) |
| 0:20–0:40 | Final prep + dress rehearsal (mentors circulate; **freeze code at 0:40**) |
| 0:40–2:20 | Demos: 4 teams × ~15 min (10 demo + 5 Q&A), strict timer, mentor + peer scoring |
| 2:20–2:45 | Retro circle + badges + next-steps mixer |

## Demo structure (every team, same skeleton)
1. **The pitch** (30 s): the problem, one sentence.
2. **The demo** (≤ 6 min): run the demo script from your spec. If hardware dies: your *recorded backup video* + explain the failure honestly — this is robotics; the rubric rewards the retro, not luck.
3. **Architecture walkthrough** (2 min): node/topic diagram on screen; justify one design choice and one thing you'd redo.
4. **Q&A** (2 min): one question per audience member minimum — teams not asking questions lose their own peer-feedback points.

## Production concerns mini-lecture (mentors, 20 min)
- **Robustness:** systemd units that restart; watchdogs (you built one in week 2); boot-to-autonomous on power-up.
- **Observability:** `ros2 bag` for data capture; structured logs; the CSV trick from week 7. "If you didn't log it, it didn't happen."
- **Testing:** the honest pyramid for club robotics — unit tests for math (kinematics!), `launch_testing` for bring-up, and a dress-rehearsal culture.
- **Security 101:** ROS 2 on a trusted LAN only; SROS2/permissions exist when a robot leaves the lab; never port-forward rosbridge.
- **Where to go next** (handout): manipulation with MoveIt 2; `ros2_control` for fancier motor stacks; outdoor/GPS autonomy; fleet management; competitions (robot race day, line-following contest, campus delivery pilot, RoboCup-style challenges); contributing to open-source ROS packages — several of you are one PR away from being upstream contributors.

## Grading (mentors + peers, rubric from syllabus §6)
- Working demo on the real robot — 10 pts
- Architecture quality (nodes, interfaces, no god-node) — 6 pts
- Spec realism vs. delivered scope, risk handling — 4 pts
- README (run book for next year's club) — 5 pts
- Retro honesty — 3 pts
- Peer feedback — 2 pts

## Retro circle prompts (each team, 2 min)
- What did we believe in week 7 that week 8 disproved?
- Which bug taught the most, and what general rule did we extract?
- What's the one upgrade we'd build with three more weeks?

## After the course
- Robots stay keyed to badge holders; open lab nights continue.
- Best capstones become next year's week-9/10 "guest modules."
- Team READMEs get merged into the club's robot documentation repo — your drift tables, wiring diagrams, and nav params are the course's real textbook.

## Mentor prep for this week
- Projector + timer + demo video fallback slot for each team; scoring sheets; badges printed; camera for the demo reel; charged spare battery for each robot; the club's "wall of fame" updated.
