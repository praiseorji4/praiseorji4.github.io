# Onyenweaku Chibueze

**Robotics & Machine Learning Engineer** · University of Lagos

I build autonomous systems end-to-end — from H-bridge PWM signals and embedded PID loops, through ROS 2 navigation stacks, up to deep-learning perception models — and I document them as carefully as I build them. My work spans mobile-robot autonomy (SLAM, Nav2, ros2_control), computer vision research (occlusion-robust and nighttime pedestrian detection), and medical-imaging ML, much of it under the AVISO Robotics Project at the University of Lagos Design Studio.

[:fontawesome-brands-github: github.com/praiseorji4](https://github.com/praiseorji4){ .md-button .md-button--primary }
[:fontawesome-solid-envelope: praiseorji4@gmail.com](mailto:praiseorji4@gmail.com){ .md-button }

---

## Featured projects

<div class="grid cards" markdown>

-   :material-robot:{ .lg .middle } **ubot — Autonomous Indoor Navigation Robot**

    ---

    A four-wheel differential-drive robot built from first principles: custom C++ ros2_control hardware interface, ESP32 PID firmware, LiDAR SLAM, and Nav2 autonomy — mapped and navigated five real indoor environments. Ships with a 55-page documentation site.

    **ROS 2 · C++ · ESP32 · Nav2 · SLAM**

    [:octicons-arrow-right-24: Case study](projects/ubot.md)

-   :material-weather-night:{ .lg .middle } **POP-YOLOv8 — Nighttime Pedestrian Detection**

    ---

    From-scratch reimplementation of a Scientific Reports 2026 detection framework for partially occluded pedestrians at night: SCI illumination enhancement, multi-scale dilated convolutions, dual-pool attention, and Ghost efficiency modules on YOLOv8.

    **PyTorch · YOLOv8 · Attention · BDD100K**

    [:octicons-arrow-right-24: Case study](projects/pop-yolov8.md)

-   :material-walk:{ .lg .middle } **Occlusion-Robust Pedestrian Detection**

    ---

    Controlled research study of what actually helps detectors find heavily occluded pedestrians — depth fusion, cross-attention, occlusion-aware augmentation, visibility supervision — evaluated on the hard subset, not the headline mAP.

    **PyTorch · Depth Fusion · CityPersons · KITTI**

    [:octicons-arrow-right-24: Case study](projects/occlusion.md)

-   :material-hospital-box:{ .lg .middle } **SFEN — 3D Liver & Tumor Segmentation**

    ---

    Forensic rebuild of a CBAM-attention 3D segmentation study on LiTS: nine silent bugs found and pinned with regression tests, then a proper 4-arm × 3-seed ablation with honest, regenerable metrics.

    **PyTorch · 3D U-Net · CBAM · Medical Imaging**

    [:octicons-arrow-right-24: Case study](projects/sfen.md)

</div>

---

## What I work with

| Area | Tools |
|---|---|
| **Robotics** | ROS 2 (Jazzy), Nav2, SLAM Toolbox, ros2_control, Gazebo (gz-sim), URDF/xacro, micro-ROS |
| **Embedded** | ESP32, Arduino, closed-loop PID motor control, serial protocols, quadrature encoders |
| **Machine learning** | PyTorch, YOLOv8, attention mechanisms, 3D segmentation, ablation-driven experimentation |
| **Languages** | Python, C++, MATLAB |
| **Engineering practice** | pytest-pinned research code, reproducible pipelines, MkDocs documentation, empirical tuning & calibration |
