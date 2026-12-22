---
layout: page
title: Symbolic Planning with Heuristic Search
description: A symbolic planner comparing BFS, A*, and a delete-relaxation heuristic, with up to 9.5× fewer states expanded.
img: assets/img/projects/symbolic-planning/warehouse-domain.png
importance: 3
category: planning
---

I implemented a symbolic planner that finds action sequences for tasks described by **predicates, preconditions, and effects**, and compared uninformed search with heuristic search. On the hardest blocks-world problem in the comparison, **A\*** expanded **9.5× fewer states** than breadth-first search (BFS) and ran about **10× faster**. I also designed a warehouse delivery domain and tested how a stronger heuristic scales.

**[Read the full report (PDF)]({{ '/assets/pdf/projects/symbolic-planning.pdf' | relative_url }})**

## The problem

Tasks such as stacking blocks or delivering crates require choosing _which_ actions to take and in what order, before any motion is planned. The number of reachable states grows rapidly with the number of objects, so a planner needs guidance toward the goal.

A more informative heuristic can reduce the search, but it also takes time to compute. I measured both sides of that trade-off.

## My solution

- **Search over symbolic states.** Each state is a set of true predicates. An action applies when its preconditions hold, and its effects produce the next state.
- **Compare uninformed and informed search.** BFS provides the baseline. A\* can use a goal-count heuristic, which counts the goal literals not yet satisfied.
- **Add a delete-relaxation heuristic.** The h<sub>max</sub> heuristic ignores the predicates that actions remove, giving a simplified problem that estimates the remaining cost.
- **Model a new domain.** In the warehouse, a robot that carries one crate at a time must deliver two crates to different wings. One wing is locked, and its key is in the other, so delivery order matters.

## Measured results

BFS and A\* on four problems, averaged over five runs:

| Problem          | BFS time (ms) | A\* time (ms) | BFS states expanded | A\* states expanded |
| ---------------- | ------------- | ------------- | ------------------- | ------------------- |
| Blocks           | 3.251         | 1.780         | 15                  | 5                   |
| BlocksEasy       | 1.135         | 0.948         | 3                   | 1                   |
| BlocksTriangle   | 579.908       | 56.967        | 701                 | 74                  |
| FireExtinguisher | 127.324       | 132.345       | 342                 | 342                 |

**Heuristic guidance depends on the domain:** A\* helped on all three blocks problems, but on FireExtinguisher it expanded exactly as many states as BFS and was slightly slower.

The warehouse domain compares all three approaches:

| Planner                  | States expanded | Time (ms) |
| ------------------------ | --------------- | --------- |
| BFS                      | 160             | 98.6      |
| A\* with goal count      | 125             | 86.3      |
| A\* with h<sub>max</sub> | 84              | 673       |

**Fewer states did not mean less time:** h<sub>max</sub> expanded about half as many states as BFS, but computing it made the search almost **7× slower** on this small problem.

## Visualizations from the experiments

{% include figure.liquid loading="eager" path="assets/img/projects/symbolic-planning/warehouse-domain.png" title="Warehouse delivery domain" alt="Map of the warehouse: a depot with the robot and two crates connects to a junction, which leads to the west wing holding the east key and to the locked east wing." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Warehouse domain: the robot delivers the west crate first, collects the east key there, then returns for the east crate and unlocks the east wing from the junction.
</div>

{% include figure.liquid path="assets/img/projects/symbolic-planning/scaling.png" title="Scaling with problem size" alt="Two line charts showing states expanded and search time rising steeply as the problem grows from 5 blocks and 2 triangles to 8 blocks and 5 triangles." class="img-fluid rounded z-depth-1" %}

<div class="caption">
A* with the delete-relaxation heuristic: growing the problem from 7 to 13 objects raised states expanded from 48 to 2,372 and search time from under half a second to about 298 seconds.
</div>

## What the results establish

Heuristics can sharply reduce symbolic search, but the benefit depends on the domain and on the cost of evaluating the heuristic. Even with stronger guidance, adding objects that were irrelevant to the goal made the problem much harder, with growth that looks exponential over the four sizes tested. The warehouse and scaling comparisons use small sets of problems, so they illustrate these trade-offs rather than establish a general ranking.

**Techniques:** symbolic planning, breadth-first search, A\*, delete relaxation.
