# 4. GMSL2 Automotive Camera Integration on NVIDIA Jetson AGX Orin

**Where:** TiHAN, IIT Hyderabad (test vehicles) · **Role:** installed, debugged and documented the camera setup
**Tech:** NVIDIA Jetson AGX Orin, JetPack / L4T, GMSL2 deserializer, V4L2, Linux kernel modules

## Problem
Autonomous vehicles need rugged automotive cameras. GMSL2 cameras connect through a deserializer board and need a matching kernel driver and device tree for the exact Jetson software version.

## What I did
```mermaid
flowchart LR
    A[GMSL2 camera<br/>automotive, IP69K] -- coax --> B[GMSL2 deserializer board]
    B --> C[Jetson AGX Orin<br/>driver + device tree]
    C --> D[/dev/video*<br/>V4L2 stream]
    D --> E[Perception / logging]
```

- Matched the camera driver package to the exact L4T version and lens type, installed the kernel and device tree patch, and verified sensor detection and the live stream.
- Found the key hardware issue: the deserializer must be powered **before** the Orin boots, or the camera is not detected.
- Wrote an installation report with step by step screenshots for the team, used for rolling out to other vehicles.

## Results
- Camera working end to end on the campus shuttle
- Repeatable install guide for other vehicles
