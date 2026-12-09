# 3. Closed Loop Simulation Testing and RL Post Training

**Where:** TiHAN, IIT Hyderabad
**My role:** I ran the simulation tests, found why the car was drifting, added fixes and did RL training
**Tools:** NVIDIA AlpaSim, AlpaGym, PyTorch, GRPO, DAPO

## The problem

A model can give good numbers on recorded data but still drift when it drives on its own. Small mistakes keep adding up and the car reaches places it never saw in training.

## What I did

```mermaid
flowchart LR
    A[Trained model] --> B[Model drives itself<br/>in AlpaSim]
    B --> C[Find the problem<br/>drift, going out of lane]
    C --> D[Training fixes]
    D --> A
    A --> E[RL post training<br/>GRPO and DAPO in AlpaGym]
    E --> B
```

1. Tested the model in **NVIDIA AlpaSim**, where the model drives in reconstructed real driving scenes, and found out why it was drifting.
2. Added three training fixes:
   * **Recovery augmentation**, so the model learns how to come back to the lane
   * **Curvature normalisation**
   * **Trajectory loss weighting**
3. Did **RL post training** with GRPO and DAPO in AlpaGym to reduce the drift further.

## Results

1. Lower ADE than the baseline model and much better lane keeping in closed loop
2. Found that the model struggles on scenes very different from the training data. This helped us plan the next data collection.

## What I learnt

Testing only on recorded data is not enough. Closed loop testing shows the real problems.
