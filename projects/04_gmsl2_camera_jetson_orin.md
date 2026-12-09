# 4. GMSL2 Automotive Camera Setup on NVIDIA Jetson AGX Orin

**Where:** TiHAN, IIT Hyderabad test vehicles
**My role:** I installed the camera, solved the issues and wrote the setup guide
**Tools:** NVIDIA Jetson AGX Orin, JetPack and L4T, GMSL2 deserializer, V4L2, Linux kernel modules

## The problem

Self driving vehicles need strong automotive cameras. GMSL2 cameras connect through a deserializer board, and they need the correct kernel driver and device tree for the exact Jetson software version. If the version does not match, the camera will not work.

<img src="../images/gmsl2_camera.jpg" width="300" alt="GMSL2 camera used on the vehicle">

*The e-con Systems GMSL2 camera I set up (IP69K rated, connects through a FAKRA coax cable)*

## How it connects

```mermaid
flowchart LR
    A[GMSL2 camera] -- coax cable --> B[GMSL2 deserializer board]
    B --> C[Jetson AGX Orin<br/>driver and device tree]
    C --> D[Video stream<br/>V4L2]
    D --> E[Perception and data logging]
```

## What I did

1. Matched the driver package with the exact L4T version and lens type, installed the kernel and device tree patch, and checked that the sensor was detected and the live video was coming.
2. Found the main hardware issue: the deserializer board must be powered on **before** the Orin boots. Otherwise the camera is not detected.
3. Wrote a step by step installation report with screenshots, so the team can set up the same camera on other vehicles.

## Results

1. Camera working fully on the TiHAN campus shuttle
2. A setup guide that the team can follow for the other vehicles
