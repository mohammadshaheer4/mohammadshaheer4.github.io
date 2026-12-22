---
layout: page
title: Task and Motion Planning under Uncertainty
description: A simulated Franka arm that learns how likely its skills are to fail, then plans around the risk with LAO*.
img: assets/img/projects/tamp-uncertainty/class-task.png
importance: 4
category: planning
---

With Rashed Albalawi and Zhuoyang Wu, I worked on a planner for robots that cannot fully observe the world and whose skills can fail. Following **TAMPURA**, the system learns skill outcome probabilities in simulation and computes a policy with **LAO\***. We evaluated it on two MuJoCo manipulation tasks with a 7-DoF Franka Panda arm. **I built the class-uncertainty task** and contributed to the report and presentation.

**[Read the full report (PDF)]({{ '/assets/pdf/projects/tamp-under-uncertainty.pdf' | relative_url }})** · **[Code](https://github.com/ralbalaw/16782_project)**

## The problem

Most task and motion planners assume that the robot sees the whole state and that every skill has one known effect. In practice, a grasp can miss a cube whose position is only roughly known, and grasping an object of unknown class can break it. A good plan must weigh how likely and how costly each outcome is.

We studied two tasks:

- **Pose uncertainty.** Stack three cubes whose positions are known only roughly. The robot must localize a cube, by pulling it with a hook, before it can pick it.
- **Class uncertainty.** Put every fruit into a bowl without breaking anything. Objects may be fruit or balls, and grasping a ball breaks it with probability **0.85**. Inspecting costs 3 while picking costs 1, so the robot must decide whether information is worth its price.

## Our solution

- **Abstract beliefs into predicates.** Continuous beliefs over poses and classes become Boolean predicates such as `known-pose` and `is-fruit`, giving a finite Markov decision process over skills.
- **Learn outcome probabilities by simulation.** Rollouts estimate how often each skill outcome occurs. Optimistic plans direct those rollouts toward actions that could matter for reaching the goal.
- **Compute risk-aware policies with LAO\*.** The search uses an admissible goal-count heuristic and solved labels that skip finished parts of the graph.
- **Interleave learning, planning, and execution.** The robot acts, updates its belief, and replans when the outcomes it sees call for it. Skills use inverse kinematics, RRT-Connect, and time-optimal trajectory generation.

## Measured results

Each method ran **50 trials per task**, with a limit of 20 skills per trial. _No learning_ treats every outcome as equally likely; _determinized_ assumes each action has the outcome it needs and replans otherwise.

| Task  | Method       | Success | Skills    | Planning calls |
| ----- | ------------ | ------- | --------- | -------------- |
| Pose  | Ours         | 45/50   | 9.7 ± 2.6 | 2.1 ± 3.3      |
| Pose  | No learning  | 47/50   | 9.5 ± 2.2 | 9.5 ± 2.2      |
| Pose  | Determinized | 45/50   | 9.7 ± 2.6 | 1.9 ± 3.2      |
| Class | Ours         | 32/50   | 4.3 ± 2.5 | 2.7 ± 1.2      |
| Class | No learning  | 50/50   | 5.7 ± 1.7 | 5.7 ± 1.7      |
| Class | Determinized | 3/50    | 2.0 ± 1.5 | 1.5 ± 0.7      |

**Class task:** learned risk raised success from **3/50 to 32/50** over the determinized planner, which picks objects without inspecting them. The no-learning baseline succeeded in all 50 trials because its assumed 50% break risk makes it always inspect first, but at a far higher planning cost: its first trial's planning calls averaged **179,708** expanded states, compared with **275** per call on the learned models.

**Policy search:** on the learned class-task models, LAO\* returned the same cost as value iteration with **898 backups instead of 4,079**. Solved labels alone removed about **38%** of the backups.

## The two tasks

{% include figure.liquid loading="eager" path="assets/img/projects/tamp-uncertainty/class-task.png" title="Class-uncertainty task" alt="Simulated Franka Panda arm above a blue bowl, with a strawberry, a tennis ball, and a baseball on a table, each marked with a question mark." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Class uncertainty: the robot does not know which objects are fruit and must decide whether to inspect before grasping.
</div>

{% include figure.liquid path="assets/img/projects/tamp-uncertainty/pose-task.png" title="Pose-uncertainty task" alt="Simulated Franka Panda arm over a table with a hook and red, green, and blue cubes surrounded by rings showing position uncertainty." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Pose uncertainty: rings show two standard deviations of each cube's position prior. The hook at the lower left is used to localize cubes.
</div>

## What the results establish

Learned outcome probabilities avoided most of the determinized planner's breaks while keeping each planning call small. They did not beat the cautious no-learning baseline on success. All 18 class-task failures were breaks: with few rollouts and no prior, a break that never appeared in simulation was treated as impossible. Planning with a prior over outcomes is the natural next step. In the pose task, every method must localize each cube first, so the methods performed alike.

**Tools:** C++, MuJoCo, OMPL, Pinocchio, Tesseract.
