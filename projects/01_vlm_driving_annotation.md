# 1. VLM Based Annotation Pipeline for Driving Data

**Where:** TiHAN, IIT Hyderabad
**My role:** I designed the pipeline, wrote the code and ran it on the full data
**Tools:** Python, Qwen VLM, vLLM, multi GPU inference

## The problem

We wanted to train a driving model which can also tell why it is taking a decision. For that, every driving clip needs labels like what is there in the scene, what the car should do and why. Doing this by hand for lakhs of clips is not possible.

## What I built

I built a two stage pipeline using a vision language model (VLM).

```mermaid
flowchart LR
    A[Driving clips<br/>camera frames and ego path] --> B[Stage 1<br/>Scene understanding<br/>22 fixed questions]
    B --> C[Stage 2<br/>Decision making<br/>11 fields]
    A --> C
    C --> D[Reasoning labels<br/>for model training]
```

**Stage 1, scene understanding.** For every clip the VLM answers 22 fixed questions like traffic signal state, signs, pedestrians and cyclists, parked vehicles, construction zone, type of junction and traffic density. Each question has fixed answer options, so the labels stay clean and easy to check.

**Stage 2, decision making.** Here I used simple rules from the car's path plus the VLM to fill 11 fields: speed action, steering action, path intent, target speed, main reason, critical object, risk level, need to stop, rationale and next plan.

**Running it at scale.** The job ran for many hours on many GPUs, so I made it safe to restart after a crash, checked images before sending them to the model, skipped broken files and kept memory usage in control.

![Example output](../images/annotation_example.jpg)

*The image above shows the label format on a public KITTI image. The real TiHAN outputs are not shared.*

## Results

1. Labelled **664K driving records** from public datasets (Waymo, CoVLA) and Indian road and campus data
2. These labels are directly used to train the reasoning to trajectory model in [Project 2](02_reasoning_to_trajectory_model.md)

## What I learnt

For large labelling jobs, fixed answer questions work much better than free text. And for long GPU jobs, making the run restart safe is more important than speed.
