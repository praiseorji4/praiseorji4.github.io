# POP-YOLOv8 — Detecting Partially Occluded Pedestrians in Nighttime Traffic

**PyTorch · YOLOv8 · Attention Mechanisms · Illumination Enhancement · BDD100K**

A from-scratch reimplementation of *POP-YOLOv8* (Liu, Zhang & Feng, **Scientific Reports, 2026** — [DOI: 10.1038/s41598-026-35146-9](https://doi.org/10.1038/s41598-026-35146-9)), an object-detection framework for partially occluded pedestrians in nighttime traffic. Built as part of the AVISO Robotics Project at the University of Lagos Design Studio.

Nighttime pedestrian detection is one of the hardest practical perception problems: low illumination destroys contrast, and partial occlusion (parked cars, other pedestrians) removes exactly the features detectors rely on. This paper attacks both at once — and reimplementing it end-to-end meant building every custom module from the equations up.

---

## Architecture

```mermaid
graph TD
    IMG["Nighttime image"] --> SCI["SCI Enhancer<br/>self-calibrated illumination correction (FP32)"]
    SCI --> BB["YOLOv8n Backbone + FEM<br/>multi-scale dilated DSConv"]
    BB --> NECK["PAN Neck<br/>C2fGhost · GhostCSB · POPAM"]
    NECK --> HEAD["Detect Head × 3 scales<br/>P3 / P4 / P5"]
    HEAD --> OUT["Detections (10 classes)"]
```

Each of the paper's contributions is implemented as a standalone, unit-tested module:

| Module | Location | Purpose |
|---|---|---|
| **FEM** | Backbone (after P4 C2f) | Multi-scale dilated depthwise-separable convolutions (dilation 1/2/3) — widens receptive field for partially visible bodies |
| **POPAM** | Neck top | Dual-pool (GAP + GMP) channel attention — re-weights features toward pedestrian-discriminative channels |
| **GhostCSB / C2fGhost** | Neck | Ghost operations replace CBS/C2f blocks — fewer parameters at equal accuracy |
| **SCI** | Input pre-processor | Self-calibrated illumination enhancement trained on the night images themselves |

---

## What the implementation covers

The project is a complete research pipeline, structured as 10 sequential notebooks over a tested `src/` package:

1. **Environment & baseline** — GPU verification, stock YOLOv8n reference run.
2. **Data** — BDD100K night-subset preparation (~70K train images), with an automatic synthetic smoke-test fallback so the whole pipeline runs without the 6.5 GB dataset.
3. **Module studies** — one notebook each for SCI, FEM, POPAM, and the Ghost blocks: theory, shape tests, and visualisation before integration.
4. **Assembly & training** — full-model construction with parameter-count verification against the paper, then joint SCI + detector training.
5. **Ablation & evaluation** — the paper's 4-configuration ablation (Table 2) and SOTA comparison (Table 3), plus GradCAM inspection and inference timing.

Target results being replicated (paper's Tables 2 & 3, BDD100K night subset):

| Configuration | P (%) | R (%) | mAP@50 (%) | Params (M) | FPS |
|---|---|---|---|---|---|
| Baseline (YOLOv8n) | 85.14 | 84.02 | 84.67 | 3.23 | 175 |
| +FEM | 86.91 | 85.11 | 86.61 | 3.46 | 162 |
| +FEM+POPAM | 87.96 | 86.61 | 87.68 | 3.62 | 155 |
| **POP-YOLOv8 (full)** | **91.01** | **88.97** | **90.86** | **3.31** | **168** |

The full model beats the YOLOv8n baseline by **+6.2 mAP@50** while adding only 0.08 M parameters — the Ghost modules claw back what FEM and POPAM add.

---

## Engineering notes

- **Constrained-hardware discipline.** The implementation was developed on a 2 GB-VRAM NVIDIA MX570 A (the paper used ≥8 GB). Batch size, AMP, and module-level testing strategies were chosen so every component could be validated locally before full-scale training.
- **Reproducibility first.** Conda-pinned environment, editable install, five pytest suites, and YAML configs for every ablation arm — the ablation table is regenerated from configs, not hand-run experiments.
- **Notebooks as lab notebook.** Each module notebook documents the maths, verifies tensor shapes against the paper, and visualises intermediate outputs before the module is trusted in assembly.

---

!!! info "Code"
    Not yet published on GitHub — available on request at [praiseorji4@gmail.com](mailto:praiseorji4@gmail.com).
