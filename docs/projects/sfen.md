# SFEN — Spatial-Attention 3D Liver & Tumor Segmentation

**PyTorch · 3D U-Net · CBAM Attention · Deep Supervision · LiTS · Reproducibility Engineering**

[:fontawesome-brands-github: praiseorji4/Spatial-Feature-Enhanced-Anomaly-Detection](https://github.com/praiseorji4/Spatial-Feature-Enhanced-Anomaly-Detection){ .md-button }

A clean, reproducible rebuild of a 3D liver-and-tumor segmentation study on the public **LiTS** dataset (131 abdominal CT volumes), supporting the manuscript *"Spatial Feature Enhanced Anomaly Detection for Liver Tumors."* The network is a 3D encoder–decoder with **CBAM attention (channel + spatial gating) at every scale** and **deep supervision**, and the contribution is a controlled 4-arm × 3-seed ablation isolating what each component adds.

<figure markdown>
  ![SFEN methodology](../assets/sfen/methodology.png){ width="700" }
  <figcaption>Method overview: spacing-aware preprocessing → CBAM-gated 3D encoder-decoder → deep-supervised outputs</figcaption>
</figure>

---

## The interesting part: forensic reproducibility

The original experiment lived in three mutually incompatible notebooks whose headline numbers could not be traced to any of them. Rather than build on sand, I audited the entire pipeline and found **nine concrete bugs**, several of which silently destroyed tumor segmentation — the recovered baseline scored liver Dice 0.916 but **tumor Dice 0.310, with 10 of 27 test volumes at exactly 0.0**.

The highlights of what the audit found:

| Bug | Effect | Fix |
|---|---|---|
| One-hot + argmax label collision | The loss taught the network that **every tumor voxel was liver** | Integer-label targets; exclusive one-hot only for Dice |
| Fixed-cube resizing | Small tumors deleted entirely from 14/131 volumes | Spacing-aware isotropic-mm resampling, with an assertion that every volume keeps ≥1 tumor voxel |
| Empty-union Dice → 1.0 | Blank predictions were *rewarded* | NaN + `nanmean` aggregation |
| Craniocaudal flips in augmentation | Anatomically invalid CT volumes | In-plane flips only |
| Attention flag never wired through | No valid attention-off control existed | Flags threaded and tested — the ablation became possible |

Every fix is pinned by a pytest assertion so it cannot silently regress, and an overfit-one-volume check (tumor Dice → 1.000) proves the corrected loss actually drives tumor prediction.

<figure markdown>
  ![Data audit diagnostics](../assets/sfen/diagnostics.png){ width="700" }
  <figcaption>Data-audit evidence figures: label handling, tumor retention under preprocessing, and class imbalance</figcaption>
</figure>

---

## The rebuilt pipeline

- **One package, one code path** (`sfen/`): config → preprocess → data → model → losses → metrics → engine → CLI.
- **Three compute presets** (2 GB laptop GPU for smoke tests, Kaggle T4/P100 for the ablation, RTX 5080 for headline numbers) sharing identical code — runs are resumable across Kaggle's 12-hour timeout.
- **The ablation** is the contribution: `base` / `attn` (CBAM) / `ds` (deep supervision) / `full`, × 3 seeds, reported as **tumor Dice mean ± std** with a paired full-vs-base significance test — never a background-inflated macro average.
- **No hand-typed numbers**: every figure and the LaTeX ablation table are regenerated from the run artifacts by a single notebook.

<figure markdown>
  ![Segmentation pipeline slice](../assets/sfen/pipeline_slice.jpg)
  <figcaption>Per-slice pipeline view: CT input, ground truth, and model prediction</figcaption>
</figure>

---

## What this project demonstrates

Medical-imaging ML fails quietly: a class-imbalance bug looks exactly like "tumors are hard." This project is a case study in **treating a research codebase like production software** — audit, regression tests, deterministic preprocessing, honest metrics — and in the difference that makes: the ablation now measures the model, not the bugs.
