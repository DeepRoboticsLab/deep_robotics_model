# Robot Models Repository

This repository contains 3D models for nine Deep Robotics robots: **Lite3**, **M20**, **M20S**, **X30**, **M20_Piper**, **DR02 Pro**, **DR02 Standard**, **S10**, and **S10_Piper**. Models are provided in MJCF, URDF, and, where available, USD formats. To visualize a model and take measurements, we recommend using this [Deep Robotics viewer](https://developer.deeprobotics.cn/viewer/) — just drag the model folder onto the web page.

High-resolution models are available on [Google Drive](https://drive.google.com/drive/folders/1EOELXUYSBPEJeD0rUIkJxnlLMDr6IHBV?usp=sharing) and are intended for use with modern simulators such as Isaac Lab and Isaac Sim. The low-resolution models bundled in this repository are provided for broad compatibility with older simulators.

S10 hardware changed its HipX (hip abduction/adduction) mechanical stops around robot serial number **110**: earlier units use **±35°** (approximately **±0.6109 rad**), while units after the change use **±32°** (**±0.55850536 rad**). This serial-number boundary is approximate; confirm the stops actually installed on the robot, including any replacements.

The S10 and S10_Piper models in this repository use the latest **±32°** limits. For robots with the earlier ±35° stops, use the corresponding limits. Encoder zero offsets depend on the robot's calibration and are separate from joint travel limits.

## Model Overview

| Robot Model | High-Resolution Render | Low-Resolution Render |
|:-----------:|:----------------------:|:---------------------:|
| **Lite3** | <img src="./images/rendered/gridless/high_res/LITE3-H-stance.png" width="320" alt="High-resolution Lite3 render" /> | <img src="./images/rendered/gridless/low_res/LITE3-stance.png" width="320" alt="Low-resolution Lite3 render" /> |
| **M20** | <img src="./images/rendered/gridless/high_res/M20-H-stance.png" width="320" alt="High-resolution M20 render" /> | <img src="./images/rendered/gridless/low_res/M20-stance.png" width="320" alt="Low-resolution M20 render" /> |
| **M20S** | <img src="./images/rendered/gridless/high_res/M20S-H-stance.png" width="320" alt="High-resolution M20S render" /> | <img src="./images/rendered/gridless/low_res/M20S-stance.png" width="320" alt="Low-resolution M20S render" /> |
| **M20_Piper** | — | <img src="./images/rendered/gridless/low_res/M20P-standing.png" width="320" alt="Low-resolution M20 Piper render" /> |
| **X30** | <img src="./images/rendered/gridless/high_res/X30-H-stance.png" width="320" alt="High-resolution X30 render" /> | <img src="./images/rendered/gridless/low_res/X30-stance.png" width="320" alt="Low-resolution X30 render" /> |
| **DR02 Pro** | <img src="./images/rendered/gridless/high_res/DR02P-H.png" width="320" alt="High-resolution DR02 Pro render" /> | <img src="./images/rendered/gridless/low_res/DR02P.png" width="320" alt="Low-resolution DR02 Pro render" /> |
| **DR02 Standard** | <img src="./images/rendered/gridless/high_res/DR02D-H.png" width="320" alt="High-resolution DR02 Standard render" /> | <img src="./images/rendered/gridless/low_res/DR02D.png" width="320" alt="Low-resolution DR02 Standard render" /> |
| **S10** | <img src="./images/rendered/gridless/high_res/S10-H-stance.png" width="320" alt="High-resolution S10 render" /> | <img src="./images/rendered/gridless/low_res/S10-stance.png" width="320" alt="Low-resolution S10 render" /> |
| **S10_Piper** | — | <img src="./images/rendered/gridless/low_res/S10P-stance.png" width="320" alt="Low-resolution S10 Piper render" /> |


## Contributors

See the [Contributors](Contributors.md) page for a list of contributors.
