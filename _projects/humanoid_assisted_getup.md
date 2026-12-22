---
layout: page
title: Human-Humanoid Assisted Getup
description: A force-aware residual policy that helps a Unitree G1 humanoid pull a person up from a chair, tested in simulation and on hardware.
img: assets/img/projects/humanoid-getup/assisted-getup.jpg
importance: 5
category: reinforcement learning
---

In a six-person team, I worked on a policy that lets a **Unitree G1 humanoid** help a seated person stand up. We trained a lightweight **force-aware residual** on top of a frozen whole-body motion tracker, GEAR-SONIC. Under a 20 N pull in simulation, it completed the lift in **97% of trials, compared with 50%** for the tracker alone. On hardware, one participant rose from a chair in **all three** selected replays.

**Team:** Haotong Zhang, Mohammad Shaheer, Samuel J. Chew, Shikun Ban, Vernon Luk, and Yucheng Li.

**[Read the final report (PDF)]({{ '/assets/pdf/projects/humanoid-assisted-getup-report.pdf' | relative_url }})** · **[View the slides (PDF)]({{ '/assets/pdf/projects/humanoid-assisted-getup-slides.pdf' | relative_url }})**

## The problem

Caregivers often help someone up by holding their hands and leaning back. A humanoid can copy that motion, but the person pulls hard over a short time: in our pull-scale recording, the combined force of both hands rose to about **80 N within one second**.

Most motion trackers see only the reference motion and the robot's own state, so they struggle to keep the hands on the lifting path under such loads. We asked whether a learned correction could fix this, and whether sensing the force helps beyond simply training under it.

## Our solution

- **Add a residual to a frozen tracker.** GEAR-SONIC already balances while replaying the motion. A small neural network adds corrections to all 29 joints, so it only has to learn how to respond to load.
- **Estimate hand forces without force sensors.** Pulls are inferred from motor torques and an arm dynamics model, with joint friction identified on the real robot.
- **Train under human-shaped pulls.** Training loads reach 60 N per hand. Half follow the measured bell-shaped profile and half are randomized. The policy's force input includes noise, bias, and up to 250 ms of delay.
- **Learn through a differentiable simulator.** Soft Analytic Policy Optimization (SAPO) trains the policy in MuJoCo Warp with **4,096 parallel environments** and **100 million steps**.

## Measured results

Each controller ran **32 paired trials** per condition. A simple stand-in for the person rises only as far as the robot's hands carry it. A _lift_ succeeds when that stand-in reaches the end of the path without the robot falling, being pulled over, or losing its grip. Hand error is the root-mean-square distance from the reference.

| Controller           | Lift, no pull | Lift, 20 N | Hand error, 20 N | Lift, 100 N | Hand error, 100 N |
| -------------------- | ------------- | ---------- | ---------------- | ----------- | ----------------- |
| Force-aware residual | 94%           | 97%        | 5.6 cm           | 31%         | 10.8 cm           |
| SONIC                | 100%          | 50%        | 9.2 cm           | 0%          | 143.6 cm          |
| FALCON               | 38%           | 16%        | 14.7 cm          | 0%          | 80.7 cm           |
| FALCON, fine-tuned   | 28%           | 44%        | 10.7 cm          | 3%          | 26.2 cm           |

**Moderate pulls:** at 20 N, the residual cut SONIC's hand error by about **40%** and lifted in 31 of 32 trials.

**Heavy pulls:** at 100 N, the residual never fell, but it completed only 10 of 32 lifts. SONIC was pulled over in every trial.

**Hardware:** the participant rose in **3 of 3** replays with the residual and **0 of 3** with base SONIC. A setup error meant SONIC replayed a different reference motion, so the two are not directly comparable.

## Visualizations from the experiments

{% include figure.liquid loading="eager" path="assets/img/projects/humanoid-getup/assisted-getup.jpg" title="Assisted getup from a chair" alt="A person seated in a red chair holds the hands of a Unitree G1 humanoid robot, which stands in front of them ready to pull. Faces are blurred." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Hardware demonstration with the residual policy, shown before the participant rises. They stood up in this replay.
</div>

{% include figure.liquid path="assets/img/projects/humanoid-getup/floor-pull.jpg" title="Pull from the floor" alt="A person sitting on the floor holds the hands of the Unitree G1 humanoid robot, with a safety gantry behind it. Faces are blurred." class="img-fluid rounded z-depth-1" %}

<div class="caption">
An informal floor pull, beyond the training conditions. Estimated peak forces were about 140 N on the left hand and 120 N on the right.
</div>

{% include figure.liquid path="assets/img/projects/humanoid-getup/pull-force.png" title="Measured pull force" alt="Pull force over time during an assisted stand-up, forming a bell-shaped curve that peaks near 80 newtons." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Combined pull of both hands during a human-assisted stand-up. This profile shaped the training loads.
</div>

## What the results establish

The residual made lifting far more reliable under moderate pulls, but **explicit force sensing helped less than we expected**. A residual trained without force input matched it at 20 N and recovered most of the tracking gain at 100 N, which suggests that training under realistic pulls matters more than sensing them. Each policy was trained once, the simulation prescribes the pulls instead of modeling a person who reacts, and the hardware tests involved one participant. Testing with more people and a responsive simulated partner are the natural next steps.

**Techniques and tools:** residual reinforcement learning, SAPO, PPO, system identification, MuJoCo Warp, Unitree G1.
