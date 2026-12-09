# 3. Closed Loop Simulation Testing and RL Post Training

**Where:** TiHAN, IIT Hyderabad · **Role:** ran closed loop tests, analysed failures, added fixes, ran RL post training
**Tech:** NVIDIA AlpaSim, AlpaGym, PyTorch, GRPO, DAPO

## Problem
A model that scores well on offline data can still **drift** when it drives on its own, because small errors add up and the car reaches states never seen in training.

## What I did
```mermaid
flowchart LR
    A[Trained model] --> B[Closed loop drive<br/>in AlpaSim]
    B --> C[Failure analysis<br/>drift, lane exits]
    C --> D[Training fixes<br/>recovery augmentation<br/>curvature normalisation<br/>trajectory loss weight]
    D --> A
    A --> E[RL post training<br/>GRPO / DAPO in AlpaGym]
    E --> B
```

- Ran the model in **NVIDIA AlpaSim** (neural reconstructed driving scenes) and analysed why it drifted.
- Added three training fixes: **recovery augmentation** (teach the car to come back to the lane), **curvature normalisation** and **trajectory loss weighting**.
- **RL post training** with GRPO and DAPO in AlpaGym to reduce closed loop drift further.

## Results
- Lower ADE than the baseline, and much tighter lane tracking in closed loop
- Found a domain gap on scenes very different from the training data, which guided the next data plan

## What I learned
Open loop metrics are not enough. Closed loop testing finds the real problems.
