---
layout: page
title: Sampling-Based Planning for a Robot Arm
description: RRT, RRT-Connect, RRT*, and PRM for a 5-DOF planar arm, with RRT* variants that cut mean path cost by up to 14%.
img: assets/img/projects/arm-planning/rrt-star-arm.png
importance: 2
category: planning
---

I implemented four sampling-based motion planners in C++ for a planar robot arm moving among obstacles: **RRT, RRT-Connect, RRT\*, and PRM**. All four solved **20 out of 20** benchmark problems within five seconds. I then extended RRT\* with informed sampling strategies that lowered its mean path cost by up to **13.95%** on a test problem.

**[Read the full report (PDF)]({{ '/assets/pdf/projects/sampling-based-arm-planning.pdf' | relative_url }})**

## The problem

An arm with five joints has a five-dimensional configuration space, where exhaustive grid search quickly becomes impractical. The planner must find a sequence of joint angles from start to goal that keeps every link clear of obstacles.

Different planners make different trade-offs between planning time, memory, and path quality. I wanted to measure those trade-offs on a shared set of problems, and see how much smarter sampling could improve RRT\*.

## My solution

- **Grow trees toward a solution.** RRT samples the goal on every tenth iteration, while RRT-Connect grows trees from both start and goal and repeatedly extends one toward the other. Both stop at the first solution.
- **Refine paths by rewiring.** RRT\* spends its full budget of **5,000 iterations** reconnecting nodes through cheaper parents.
- **Build a reusable roadmap.** PRM connects **1,000 collision-free samples** to nearby neighbors, then finds a path with Dijkstra's algorithm.
- **Focus RRT\* sampling.** _Node rejection_ (NR) discards samples that cannot improve the best solution. _Local biasing_ (LB) samples near the current best path. A combined variant (CO) uses both.

Path cost is the total joint-angle movement in radians, measured with a wrapped L1 distance. Collision checks use joint increments of at most π/20 radians.

## Measured results

Each planner ran once on each of 20 start–goal pairs, on the same map with five degrees of freedom.

| Planner     | Mean time (s) | Success within 5 s | Mean vertices | Mean path cost |
| ----------- | ------------- | ------------------ | ------------- | -------------- |
| RRT         | 0.0173        | 100%               | 33.10         | 13.0076        |
| RRT-Connect | 0.0169        | 100%               | 64.00         | 15.1104        |
| RRT\*       | 0.4621        | 100%               | 616.75        | 11.7624        |
| PRM         | 0.2249        | 100%               | 1,002.00      | 12.0366        |

**Speed versus quality:** RRT-Connect was fastest on average, narrowly ahead of RRT. RRT\* produced the lowest-cost paths, about **22% below RRT-Connect**, but took longer because it uses its entire sampling budget. PRM came close to RRT\* in path cost at roughly half the time, even though it rebuilt its roadmap for every query.

The RRT\* variants ran ten times each on one start–goal pair, sharing the same ten random seeds:

| Variant             | Mean cost at 500 iterations | Mean cost at 5,000 iterations | Reduction vs. RRT\* |
| ------------------- | --------------------------- | ----------------------------- | ------------------- |
| RRT\*               | 10.7410                     | 10.2429                       | –                   |
| Node rejection (NR) | 10.4989                     | 9.8154                        | 4.17%               |
| Local biasing (LB)  | 10.4369                     | 8.9517                        | 12.61%              |
| Combined (CO)       | 10.4270                     | 8.8142                        | 13.95%              |

## Visualizations from the experiments

{% include figure.liquid loading="eager" path="assets/img/projects/arm-planning/rrt-star-arm.png" title="RRT* arm trajectory" alt="Successive poses of a five-link planar arm, drawn in green with red end-effector points, sweeping past black obstacles." class="img-fluid rounded z-depth-1" %}

<div class="caption">
An RRT* solution for the five-link arm. Green lines show successive arm poses, red points the end effector, and black regions the obstacles.
</div>

{% include figure.liquid path="assets/img/projects/arm-planning/rrt-star-variants.png" title="RRT* variant comparison" alt="Mean best path cost over 5000 iterations for RRT*, node rejection, local biasing, and the combined variant, with the combined variant lowest." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Mean best path cost over ten runs. Vanilla RRT* plateaued from iteration 2,500, while local biasing and the combined variant kept improving through iteration 5,000.
</div>

## What the results establish

The benchmark shows a clear trade-off between fast first solutions and lower-cost paths. For repeated queries in a fixed environment, I would choose PRM, because its roadmap could be built once and reused; that reuse was not measured here. PRM is less suited to changing maps, and uniform sampling can struggle in narrow passages. The variant comparison covers one start–goal pair, so it does not establish a ranking across maps or problems.

**Tools:** C++, CMake, Python, NumPy, Matplotlib.
