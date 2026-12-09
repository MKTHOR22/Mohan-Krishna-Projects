# 2. Reasoning to Trajectory Driving Model

**Where:** TiHAN, IIT Hyderabad
**My role:** I set up the training, found and fixed bugs and improved the results
**Tools:** PyTorch, VLM backbone, trajectory expert, training on 8 GPUs

## The problem

Normal end to end driving models give a path but do not say why. We wanted a model which first writes a short reason (for example, "signal is red, so slow down") and then gives the future path based on that reason.

![Reasoning and trajectory example](../images/reasoning_trajectory_example.jpg)

## How it works

```mermaid
flowchart LR
    A[Camera images] --> B[VLM backbone]
    N[Navigation command<br/>and past path] --> B
    B --> C[Reasoning text]
    B --> D[Trajectory expert]
    C -.guides.-> D
    D --> E[Future path<br/>waypoints]
```

## What I did

1. Implemented a reasoning to trajectory model similar to NVIDIA Alpamayo, trained using the labels from [Project 1](01_vlm_driving_annotation.md).
2. Ran multi GPU training on 8 GPUs with proper checkpoint and resume.
3. **Found and fixed a gradient leak bug.** The path loss was wrongly changing the reasoning part of the model. After the fix, the path learning became better.
4. **Fixed learning rate schedule issues** which were making the model worse after resuming training.

## Results

1. Path error (ADE) came lower than the baseline model after the fixes
2. The model was then tested in closed loop simulation, see [Project 3](03_closed_loop_sim_and_rl.md)

## What I learnt

When the result is not good, first check our own code (loss, schedule, resume logic) before saying the model is weak.
