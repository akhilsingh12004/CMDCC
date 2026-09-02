# Dataset Policy & Licensing Guidelines — AI Kavach: CM-DCC

## Overview

This directory provides guidelines for accessing and structuring research datasets evaluated by **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**.

> [!CAUTION]
> **STRICT DATASET POLICY — DO NOT COMMIT DATASETS TO GIT:**  
> Research datasets (video, audio, or extracted frame arrays) **must never be committed to this GitHub repository**. The `.gitignore` file explicitly excludes `data/raw/` and `data/processed/`.

---

## Benchmark Datasets & Official Access

Developers and evaluators must obtain access to public benchmark corpora through their official distribution channels and licensing terms:

### 1. FaceForensics++ (FF++)
- **Description:** Benchmark corpus containing 1,000 original video sequences and 4,000 synthetic videos generated via 4 manipulation methods (Deepfakes, Face2Face, FaceSwap, NeuralTextures).
- **Official Access:** Submit an academic access request form to the official FaceForensics research team repository: [github.com/FFmpeg/FaceForensics](https://github.com/ondyari/FaceForensics).
- **Compliance:** Usage must adhere to the FaceForensics Terms of Use for non-commercial research.

### 2. Deepfake Detection Challenge (DFDC)
- **Description:** Comprehensive deepfake dataset featuring over 100,000 video clips created using diverse generative models, lighting conditions, and audio manipulations.
- **Official Access:** Download via the official Kaggle / Meta research platform: [kaggle.com/c/deepfake-detection-challenge](https://www.kaggle.com/c/deepfake-detection-challenge/data).
- **Compliance:** Usage subject to the official DFDC Competition Rules and License Agreement.

---

## Planned Local Folder Directory Layout

When setting up local development environments, arrange downloaded datasets according to the following directory layout (which remains unversioned in `.gitignore`):

```
data/                           # (Git-tracked directory containing only README.md)
├── raw/                        # (Ignored by git)
│   ├── faceforensics/
│   │   ├── original_sequences/
│   │   └── manipulated_sequences/
│   └── dfdc/
│       ├── train_sample_videos/
│       └── metadata.json
└── processed/                  # (Ignored by git)
    ├── audio_16k/
    ├── landmarks_mesh/
    └── normalized_features/
```
