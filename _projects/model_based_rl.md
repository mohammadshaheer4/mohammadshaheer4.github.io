---
layout: page
title: Model-Based RL with Learned Dynamics
description: Neural network dynamics models combined with model predictive control on obstacle avoidance, reaching, and HalfCheetah tasks.
img: assets/img/projects/model-based-rl/cheetah.png
importance: 4
category: reinforcement learning
---

I implemented a **model-based reinforcement-learning pipeline** that learns how an environment behaves, then plans actions with that model. It combines neural network dynamics models with **model predictive control (MPC)** and retrains on the data it collects. I evaluated it on Obstacles, Reacher, and HalfCheetah, and studied how planning horizon, candidate actions, and ensemble size affect performance.

**[Read the full report (PDF)]({{ '/assets/pdf/projects/model-based-rl.pdf' | relative_url }})**

## The problem

Model-free methods learn from rewards alone and can need a lot of interaction. A learned dynamics model lets an agent predict the outcome of actions before trying them.

The difficulty is that the model is imperfect. Small prediction errors accumulate over a long plan, and a model trained only on random behavior may be inaccurate in the states that matter for the task.

## My solution

- **Predict changes in state.** A neural network learns the normalized difference between the current and next state, given an action.
- **Plan by random shooting.** At each step, the planner samples candidate action sequences, predicts their outcomes, and scores their rewards.
- **Replan at every step.** MPC executes only the first action of the best sequence, then plans again from the new state, which limits the effect of model errors.
- **Improve the model with its own data.** New experience joins a replay buffer, and the model retrains on the growing dataset. An ensemble averages predictions from several networks.

## Measured results

First, I trained three HalfCheetah dynamics models on 20,000 random transitions and compared their multi-step prediction error:

| Hidden layers | Units per layer | Training steps | Prediction error |
| ------------- | --------------- | -------------- | ---------------- |
| 1             | 32              | 500            | 0.291            |
| 2             | 250             | 5              | 1.636            |
| 2             | 250             | 500            | 0.078            |

**Capacity needs training:** the larger network had the lowest error after 500 steps, about **3.7× lower** than the small network, but the highest error after only 5.

Next, I combined the models with MPC. These returns are approximate values read from the learning curves:

| Environment | Return with random actions | Final evaluation return | Training iterations |
| ----------- | -------------------------- | ----------------------- | ------------------- |
| Obstacles   | −160                       | −30                     | 12                  |
| Reacher     | −1,850                     | −270                    | 15                  |
| HalfCheetah | −2,500                     | 260                     | 20                  |

**Planner settings on Reacher:**

- **Planning horizon:** a horizon of 30 performed worst. Horizons of 5 and 15 were close after the first few iterations.
- **Candidate sequences:** sampling 1,000 sequences gave consistently better evaluation returns than sampling 100.
- **Ensemble size:** a single model had the largest drops in evaluation return. Ensembles of 3 and 5 performed similarly.

## Visualizations from the experiments

{% include figure.liquid loading="eager" path="assets/img/projects/model-based-rl/cheetah.png" title="HalfCheetah learning curve" alt="HalfCheetah training return jumps from about negative 2500 to positive after one iteration, then training and evaluation returns stay near 300." class="img-fluid rounded z-depth-1" %}

<div class="caption">
HalfCheetah: the first training point uses random actions. Later points use MPC with the learned model.
</div>

{% include figure.liquid path="assets/img/projects/model-based-rl/dynamics-predictions.png" title="Learned dynamics predictions" alt="Grid of small plots comparing predicted and true HalfCheetah state values over ten steps, with the two curves following each other closely in most plots." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Best HalfCheetah model: predictions (red) and true states (green) for each state element over a fixed action sequence.
</div>

{% include figure.liquid path="assets/img/projects/model-based-rl/planning-horizon.png" title="Effect of planning horizon" alt="Reacher evaluation and training returns for planning horizons of 5, 15, and 30, with horizon 30 lowest for most of training." class="img-fluid rounded z-depth-1" %}

{% include figure.liquid path="assets/img/projects/model-based-rl/candidate-sequences.png" title="Effect of candidate action sequences" alt="Reacher evaluation and training returns for 100 and 1000 candidate action sequences, with 1000 sequences higher throughout most of training." class="img-fluid rounded z-depth-1" %}

<div class="caption">
Reacher: long planning horizons reduced performance, consistent with accumulating model error, while more candidate sequences improved it.
</div>

## What the results establish

Learned dynamics and replanning were enough to improve greatly on random behavior in all three environments, mostly within the first few iterations. Longer plans and larger ensembles did not automatically help. Low prediction error alone also does not guarantee good control: random shooting can miss rare high-reward plans, and small errors matter more near goals and obstacles. Each configuration ran once, so small differences between settings should be read cautiously.

**Tools:** Python, PyTorch, NumPy, Gym, MuJoCo, TensorBoard, Matplotlib.
