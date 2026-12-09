# 2. Reasoning to Trajectory Driving Model

**Where:** TiHAN, IIT Hyderabad · **Role:** implemented training, debugged and improved the model
**Tech:** PyTorch, vision language model backbone, trajectory expert, multi GPU training (8 GPUs)

## Problem
End to end driving models predict a path but do not say *why*. We want a model that first writes a short reasoning (chain of causation, e.g. "pedestrian crossing ahead, so slow down") and then predicts the future trajectory based on that reasoning.

## What I built
```mermaid
flowchart LR
    A[Camera images] --> B[VLM backbone]
    N[Navigation command<br/>+ past path] --> B
    B --> C[Reasoning text<br/>chain of causation]
    B --> D[Trajectory expert]
    C -.conditions.-> D
    D --> E[Future trajectory<br/>waypoints]
```

- Implemented a reasoning to trajectory model in the style of NVIDIA Alpamayo, trained with the labels from [Project 1](01_vlm_driving_annotation.md).
- Multi GPU training on 8 GPUs with checkpoint and resume.
- **Found and fixed a gradient leak bug:** gradients from the trajectory loss were flowing back into the reasoning part where they should not. Fixing it improved trajectory learning.
- **Fixed learning rate schedule issues** that were causing a regression after resume.

## Results
- Trajectory error (ADE) lower than the baseline model after the fixes
- Model tested in closed loop simulation ([Project 3](03_closed_loop_sim_and_rl.md))

## What I learned
When a result looks weak, check your own code (loss wiring, schedules, resume logic) before blaming the model.
