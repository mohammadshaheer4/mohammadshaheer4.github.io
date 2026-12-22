---
layout: page
title: Deep Q-Learning and Actor-Critic Control
description: DQN, Double DQN, and actor-critic agents in PyTorch, reaching the maximum return on CartPole and InvertedPendulum.
img: assets/img/projects/q-learning-actor-critic/dqn-comparison.png
importance: 3
category: reinforcement learning
---

I implemented **deep Q-learning (DQN), Double DQN, and actor-critic** agents in PyTorch and evaluated them on three control tasks. The actor-critic agent finished at the maximum return on both **CartPole (200)** and **InvertedPendulum (1,000)**. On LunarLander, I compared DQN with Double DQN across **three random seeds** each.

**[Read the full report (PDF)]({{ '/assets/pdf/projects/q-learning-actor-critic.pdf' | relative_url }})**

## The problem

Policy gradients that rely on complete-trajectory returns can be noisy and need many samples. Learning a value function offers another signal: it estimates future reward from each step.

That estimate brings its own difficulties. Q-learning can overestimate action values, and a critic that learns from its own predictions chases a moving target. I implemented methods that address both issues and examined how stable the resulting learning was.

## My solution

- **Learn action values from replayed experience.** DQN stores up to 50,000 transitions in a replay buffer, samples batches of 32, and updates a separate target network every 3,000 steps.
- **Reduce overestimation with Double DQN.** The online network chooses the next action while the target network evaluates it.
- **Replace trajectory returns with a learned critic.** Actor-critic estimates each action's advantage from the immediate reward and the critic's value of the next state, without bootstrapping past terminal states.
- **Refresh the critic's targets.** Each iteration recomputes targets **10 times**, with **10 gradient steps** per set of targets.

## Measured results

These values come from the saved training logs. LunarLander reports the mean and standard deviation across three seeds after 300,000 steps. Best return is the highest average return each run reached.

| LunarLander agent | Final average return | Best average return |
| ----------------- | -------------------- | ------------------- |
| DQN               | 82.3 ± 26.4          | 103.3 ± 12.8        |
| Double DQN        | 89.2 ± 51.5          | 111.2 ± 25.7        |

**DQN versus Double DQN:** Double DQN had slightly higher means, but the difference is much smaller than the variation between seeds. Its final returns ranged from **21.9 to 147.0**, so three runs do not separate the two methods.

Actor-critic ran once per environment, with 100 training iterations:

| Environment      | Batch size | First evaluation return | First iteration at maximum | Final evaluation return |
| ---------------- | ---------- | ----------------------- | -------------------------- | ----------------------- |
| CartPole         | 1,000      | 25.12                   | 12                         | 200.00                  |
| InvertedPendulum | 5,000      | 15.38                   | 27                         | 1,000.00                |

**Stability:** reaching the maximum did not mean staying there. InvertedPendulum returned to 1,000 by the end, but its evaluation return dropped sharply several times along the way.

## Visualizations from the experiments

{% include figure.liquid loading="eager" path="assets/img/projects/q-learning-actor-critic/dqn-comparison.png" title="DQN and Double DQN on LunarLander" alt="Average and best returns for DQN and Double DQN on LunarLander over 300,000 steps, with overlapping standard deviation bands." class="img-fluid rounded z-depth-1" %}

<div class="caption">
LunarLander: mean return across three seeds, with shading for one standard deviation. The two methods overlap for most of training.
</div>

{% include figure.liquid path="assets/img/projects/q-learning-actor-critic/cartpole.png" title="Actor-critic on CartPole" alt="CartPole evaluation return over 100 iterations, reaching 200 early, fluctuating, then holding near 200 from iteration 50." class="img-fluid rounded z-depth-1" %}

<div class="caption">
CartPole: evaluation return first reached 200 at iteration 12 and stayed near it for most of the second half of training.
</div>

{% include figure.liquid path="assets/img/projects/q-learning-actor-critic/inverted-pendulum.png" title="Actor-critic on InvertedPendulum" alt="InvertedPendulum evaluation return over 100 iterations, rising to 1000 by iteration 27 with several sharp temporary drops afterward." class="img-fluid rounded z-depth-1" %}

<div class="caption">
InvertedPendulum: evaluation return first reached 1,000 at iteration 27, with several temporary collapses before finishing at 1,000.
</div>

## What the results establish

The experiments show that all three implementations learn their tasks. They do not show that Double DQN outperforms DQN, given the spread across only three seeds. The actor-critic results are single runs, and their temporary drops show why a final return alone does not demonstrate stable learning.

**Tools:** Python, PyTorch, NumPy, Gym, MuJoCo, Box2D, TensorBoard, Matplotlib.
