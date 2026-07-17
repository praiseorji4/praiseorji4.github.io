# Occlusion-Robust Pedestrian Detection

**PyTorch · YOLOv8 · Depth Fusion · Cross-Attention · Occlusion-Aware Augmentation**

[:fontawesome-brands-github: praiseorji4/Occlusion](https://github.com/praiseorji4/Occlusion){ .md-button }

An ongoing research project investigating **what actually helps a single-stage detector find heavily occluded pedestrians** — attention modules, monocular depth as a second modality, occlusion-aware augmentation, or explicit visibility supervision — evaluated the honest way: on the *hard* (heavily occluded) subset, not the headline mAP.

---

## The question

Standard detection benchmarks reward average-case performance, and heavily occluded pedestrians are rare enough that a detector can score well while missing most of them. This project fixes the evaluation first — **checkpoints are selected on AP over the hard occluded subset (`AP_hard`), never on mAP@0.5** — and then runs a controlled ladder of model variants to isolate which interventions genuinely move that number.

## The experiment ladder

Eight model configurations, each isolating one idea, all sharing one base config (YOLOv8s, 640 px, AdamW, fixed seed):

| ID | Variant | Question it answers |
|---|---|---|
| M0 | Baseline YOLOv8s | Where do we start? |
| M1 | Blind occlusion augmentation | Does pasting occluders help at all? |
| M2 | Label-aware augmentation | Does the model need to *know* what's occluded? |
| M3 | FEM + POPAM attention | Do receptive-field and channel-attention modules transfer to this problem? |
| M4 | Early depth fusion | Inject monocular depth at the input? |
| M5 | Late depth fusion | …or merge it at the feature level? |
| M6 | Cross-attention depth fusion | …or let the two modalities attend to each other? (applied at P4) |
| M7 | Visibility-map head | Does predicting *how visible* each pedestrian is act as useful auxiliary supervision? |
| M8 | Full system | Best combination: FEM + POPAM + cross-attention depth fusion + visibility head |

Supporting machinery built for this: an **occluder bank** for synthetic occlusion augmentation with correct label geometry, a **monocular-depth precomputation** pipeline, an augmentation-strength sweep (p = 0.2/0.4/0.6), and a hard-subset evaluation harness — across CityPersons and KITTI pedestrian data.

The training loss combines detection with a visibility-map term (ramped in over 60 epochs) and an occlusion-consistency term — with negative results documented rather than discarded (λ_occ = 0 is a recorded finding, and cross-attention at P3 is documented as infeasible on available memory).

## Workflow

Eleven notebooks drive the study end-to-end — data verification, baseline, augmentation sweep, hard-subset construction, depth precomputation, fusion experiments, the full system, ablation, held-out test evaluation, and paper-figure generation — over a shared `src/` package (datasets, depth, fusion modules, occluder bank, metrics, plotting).

!!! note "Status"
    Active research — the experiment matrix is defined and the pipeline is built; training runs and the results write-up are in progress. Code is on GitHub at [praiseorji4/Occlusion](https://github.com/praiseorji4/Occlusion).
