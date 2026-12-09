# 1. Large Scale VLM Annotation Pipeline for Driving Data

**Where:** TiHAN, IIT Hyderabad · **Role:** designed and built the pipeline, ran it at scale
**Tech:** Python, Qwen-VL (vision language model), vLLM, multi GPU inference

## Problem
To train a driving model that can *explain* its decisions, every driving clip needs labels like "what is in the scene" and "what should the car do and why". Labelling hundreds of thousands of clips by hand is not possible.

## What I built
A **two stage annotation pipeline** using a vision language model:

```mermaid
flowchart LR
    A[Driving clips<br/>camera frames + ego path] --> B[Stage 1: Scene understanding<br/>22 closed set questions<br/>VLM]
    B --> C[Stage 2: Decision making<br/>11 fields<br/>rules + VLM]
    A --> C
    C --> D[Reasoning labels<br/>for model training]
```

- **Stage 1, scene understanding:** the VLM answers 22 fixed questions per clip (traffic light, signs, pedestrians, parked vehicles, construction zone, intersection type, traffic density and more). Fixed answer options keep the labels clean and easy to check.
- **Stage 2, decision making:** a hybrid of geometry rules and the VLM produces 11 fields: speed action, steering action, path intent, target speed, reason, critical object, risk level, need to stop, rationale and next plan.
- **Production engineering:** resumable chunked runs (safe restart after crash), image checks before batching, bad file skipping, bounded memory, and parallel runs on multiple GPUs.

## Results
- **664K driving records** annotated from public datasets (including Waymo and CoVLA) and Indian road and campus data
- Labels used directly for training the reasoning to trajectory model ([Project 2](02_reasoning_to_trajectory_model.md))

## What I learned
Closed set questions beat free text for large scale labelling. Making long GPU jobs restart-safe matters more than raw speed.
