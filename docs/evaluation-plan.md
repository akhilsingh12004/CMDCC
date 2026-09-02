# Evaluation Plan & Benchmark Methodology — AI Kavach: CM-DCC

## Overview

This document outlines the evaluation methodology, dataset split strategy, performance metrics, and ablation study plan proposed for evaluating **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**.

> [!IMPORTANT]
> **Planned Evaluation Objectives:**  
> All metrics, target thresholds, and evaluation procedures detailed below represent **planned benchmark evaluation objectives** to be executed during the prototype testing phase. No benchmark results have been fabricated.

---

## 1. Benchmark Datasets

Evaluation will be conducted using established, peer-reviewed deepfake research datasets:

| Dataset | Primary Focus | Sample Size | License / Access |
| :--- | :--- | :--- | :--- |
| **FaceForensics++ (FF++)** | Multi-generator video manipulation (Deepfakes, Face2Face, FaceSwap, NeuralTextures) | 1,000 original clips, 4,000 manipulated clips | Academic research license via official submission |
| **Deepfake Detection Challenge (DFDC)** | Real-world wild conditions, lighting variations, audio dubbing, multi-person scenes | 100,000+ video clips | Official Kaggle / Meta research license |

---

## 2. Dataset Split Strategy

To ensure rigorous validation and prevent data leakage:

```
Total Evaluation Corpus
  ├── 60% Training / Calibration Split (MLP Fusion Weight Tuning)
  ├── 20% Validation Split (Hyperparameter Optimization)
  └── 20% Unseen Generalization Test Split (Novel Generators & Compression)
```

- **Speaker Disjoint Splits:** No individual speaker appearing in the training set will be present in the validation or test splits.
- **Generator Isolation:** The unseen generalization test set will evaluate performance against manipulation methods not exposed to the model during MLP fusion training.

---

## 3. Evaluation Metrics & Performance Targets

Target performance thresholds designed for prototype validation:

| Metric | Definition / Calculation | Target Objective |
| :--- | :--- | :--- |
| **AUC-ROC** | Area under Receiver Operating Characteristic curve | $\ge 0.90$ |
| **Precision** | $\frac{TP}{TP + FP}$ — Ratio of correctly identified deepfakes | $\ge 0.90$ |
| **Recall** | $\frac{TP}{TP + FN}$ — Ratio of total deepfakes detected | $\ge 0.88$ |
| **F1-Score** | $2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$ | $\ge 0.89$ |
| **False Positive Rate (FPR)** | $\frac{FP}{FP + TN}$ — Authentic videos misidentified as deepfakes | $< 5\%$ |
| **Inference Latency** | End-to-end processing time per 15-second video clip | $< 10\text{ s}$ (CPU-only) |

---

## 4. Ablation Study Strategy

To evaluate the contribution of each individual signal and prove the necessity of multi-modal fusion, an ablation study will compare 7 model configurations:

```
                 Ablation Matrix
┌─────────────────────────────────────────────────┐
│ Config 1: Lip-Sync Only (DTW)                   │
│ Config 2: Blink Dynamics Only (EAR)             │
│ Config 3: Pose–Prosody Only (Correlation)       │
│ Config 4: Lip-Sync + Blink Dynamics             │
│ Config 5: Lip-Sync + Pose–Prosody               │
│ Config 6: Blink Dynamics + Pose–Prosody         │
│ Config 7: Full Tri-Signal Fusion (CM-DCC)       │
└─────────────────────────────────────────────────┘
```

### Purpose of Ablation
1. **Single-Signal Isolation:** Determine the baseline accuracy of individual extractors.
2. **Dual-Signal Combinations:** Measure performance gains when pairing temporal lip-sync with physiological or behavioral signals.
3. **Full Fusion Validation:** Verify whether tri-signal MLP fusion achieves statistically significant reduction in False Positive Rate (FPR) compared to single-signal detectors.
