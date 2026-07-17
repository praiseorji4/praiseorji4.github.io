# Projects

Four projects spanning the autonomy stack — from embedded motor control to deep-learning perception.

| Project | One line | Stack |
|---|---|---|
| [ubot](ubot.md) | Autonomous indoor navigation robot built from first principles; mapped 5 real environments | ROS 2, C++, ESP32, Nav2, SLAM Toolbox |
| [POP-YOLOv8](pop-yolov8.md) | Reimplementation of a Scientific Reports 2026 framework for nighttime occluded-pedestrian detection | PyTorch, YOLOv8, BDD100K |
| [Occlusion](occlusion.md) | Controlled study of occlusion-robustness interventions, judged on the hard subset | PyTorch, depth fusion, CityPersons/KITTI |
| [SFEN](sfen.md) | Forensic rebuild of a 3D liver-tumor segmentation study — 9 bugs found, pinned, and ablated away | PyTorch, 3D U-Net, CBAM, LiTS |

!!! tip "A theme"
    Across all four: **measure the thing that matters, and write down what's broken.** Checkpoint on `AP_hard` rather than mAP; report tumor Dice rather than a background-inflated average; keep a known-issues register for the robot. Honest evaluation is the through-line.
