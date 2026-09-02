# AI Kavach — CM-DCC

### **Cross-Modal Deepfake Consistency Checker**

[![Track: AI Kavach](https://img.shields.io/badge/Track-AI_Kavach-00F0FF?style=flat-square)](https://github.com/akhilsingh12004/CMDCC)
[![Challenge: Terrier Cyber Quest 2026](https://img.shields.io/badge/Challenge-Terrier_Cyber_Quest_2026-10B981?style=flat-square)](https://github.com/akhilsingh12004/CMDCC)
[![Status: Proposal / Pre-Prototype](https://img.shields.io/badge/Status-Proposal_%2F_Pre--Prototype-F59E0B?style=flat-square)](file:///d:/cmdcc/CMDCC/docs/roadmap.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](file:///d:/cmdcc/CMDCC/LICENSE)

---

## Overview

Modern generative AI models can generate highly realistic synthetic videos of individuals speaking. However, single-modality deepfake detectors—which rely solely on spatial pixel artifacts, blending boundaries, or specific neural network signatures—frequently degrade when encountering unseen generative architectures, post-processing compression, or low-bitrate defence briefing videos.

**AI Kavach — CM-DCC (Cross-Modal Deepfake Consistency Checker)** introduces an explainable, multi-signal verification approach tailored for defence-briefing-style media. Instead of relying on a single neural artifact classifier, CM-DCC evaluates physical and physiological consistency across three complementary channels:

1. **Lip-Sync Consistency:** Temporal alignment between spoken phonemes and visual viseme (mouth) movements.
2. **Blink Dynamics:** Eye Aspect Ratio (EAR) patterns evaluated against natural inter-blink frequency distributions.
3. **Pose–Prosody Correlation:** Correlation between speech prosody (pitch and energy contour) and natural head motion dynamics (3D Euler angles).

Because deepfake generators typically optimize individual modalities in isolation or struggle to synchronize multi-modal physiological features, cross-signal discrepancies reveal manipulation even when visual artifacts are erased.

---

## Defence Motivation

High-stakes defence communication environments face emerging threats from synthetic media manipulation, including:
- **Fabricated Leadership & Commander Briefings:** Synthetic videos purporting to convey operational directives or strategic guidance.
- **Manipulated Defence Media:** Alteration of authentic briefing footage to alter spoken statements, context, or tone.
- **Platform Misinformation:** Rapid dissemination of spoofed video content across messaging channels and social networks during crisis scenarios.
- **Decision Support for Forensic Analysts:** High-volume video triage assistance for media-forensics specialists under tight operational timelines.

> [!NOTE]
> **Proposed Scope:**  
> CM-DCC is **proposed for defence-media verification** and **designed to support defence media-forensics workflows**. It is not currently deployed by operational armed forces, but serves as a pre-prototype research proposal for Terrier Cyber Quest 2026 under the AI Kavach track.

---

## Core Concept

```
Audio + Lips + Blink + Pose
        ↓
Cross-Modal Consistency
        ↓
Explainable Verdict
```

> **"Don't just detect the fake — identify where the signals disagree."**

---

## Architecture & System Flow

![System Architecture](file:///d:/cmdcc/CMDCC/diagrams/system-architecture.png)

```mermaid
flowchart TD
    A[Video Input] --> B[Pre-processing]
    B --> C[Audio Stream]
    B --> D[Video Frames]

    C --> E[Phoneme Extraction]
    D --> F[Face Landmark Tracking]

    E --> G[Lip-Sync Analysis]
    F --> H[Blink Dynamics]
    F --> I[Head Motion]

    C --> J[Speech Prosody]
    I --> K[Pose-Prosody Correlation]

    G --> L[Fusion Engine]
    H --> L
    K --> L

    L --> M[Authenticity Confidence]
    M --> N[Explainable Anomaly Report]
```

### End-to-End Pipeline

![Detection Pipeline](file:///d:/cmdcc/CMDCC/diagrams/detection-pipeline.png)

The complete end-to-end processing pipeline consists of 10 modular stages:

1. **Video Ingestion:** Ingest raw MP4/MKV video input locally.
2. **Pre-Processing:** Standardize video container, extract raw video frames, and demux audio.
3. **Audio Feature Extraction:** Extract 16kHz PCM audio stream and compute mel-spectrograms.
4. **Visual Landmark Extraction:** Track 468 3D facial landmarks per frame using MediaPipe Face Mesh.
5. **Lip-Sync Analysis:** Perform Dynamic Time Warping (DTW) between audio phoneme sequences and mouth visemes.
6. **Blink Dynamics Analysis:** Compute Eye Aspect Ratio (EAR) across time and evaluate inter-blink interval distributions.
7. **Pose–Prosody Correlation:** Measure cross-correlation between audio pitch/energy contour and head motion Euler angles.
8. **Multi-Signal Fusion:** Pass normalized consistency vectors through a lightweight Multi-Layer Perceptron (MLP) ensemble.
9. **Authenticity Confidence Scoring:** Compute overall confidence score based on multi-signal consensus.
10. **Explainable Report Generation:** Output a structured JSON report detailing timestamped anomaly windows and per-modality flags.

---

## Signal Analysis Breakdown

### 1. Lip-Sync Consistency
Spoken speech phonemes derived via acoustic forced-alignment (using Wav2Vec2 tuned for regional speech) are mapped to visual mouth viseme distances extracted from facial landmark subsets. **Dynamic Time Warping (DTW)** calculates the optimal alignment path and distance metric. High alignment distance indicates asynchronous audio-visual generation.

### 2. Blink Dynamics Analysis
Natural human blinks follow distinct physiological timing (typically 12–20 blinks/min with rapid closing phase and gradual reopening). Using 468-point facial mesh tracking, the **Eye Aspect Ratio (EAR)** is computed per frame. Abnormal blink rates, static eye states, or unnatural EAR slope trajectories trigger blink anomaly flags.

### 3. Pose–Prosody Correlation
Authentic speakers naturally emphasize speech pitch (F0) and energy peaks with micro head movements (nodding, tilting, or rotational emphasis). Audio pitch/energy dynamics extracted via Librosa are correlated with head pose 3D Euler angles (Pitch, Yaw, Roll). Low or inverse cross-correlation indicates decoupled head motion synthesis.

### 4. Lightweight MLP Fusion
The signal-agreement scores from the three modalities are combined using a lightweight Multi-Layer Perceptron (MLP) fusion layer.

> **No single signal determines the final verdict.**  
> The final call is based on agreement across multiple modalities rather than relying on one isolated detector.

---

## Explainable Output Schema

Below is an **illustrative JSON output structure** demonstrating how CM-DCC formats forensic analysis results for media analysts.

```json
{
  "verdict": "SUSPICIOUS",
  "confidence": null,
  "signals": {
    "lip_sync": "ANOMALOUS",
    "blink_dynamics": "NORMAL",
    "pose_prosody": "ANOMALOUS"
  },
  "mismatch_windows": [
    {
      "start": "00:12",
      "end": "00:15",
      "reason": "audio-visual mismatch"
    }
  ]
}
```

*Note: All values above are illustrative schema examples. Benchmark confidence values will be populated following prototype model training.*

---

## Proposed Technology Stack

| Component | Technology | Proposed Role |
| :--- | :--- | :--- |
| **Language** | Python 3.10+ | Core development and signal processing pipeline |
| **Deep Learning** | PyTorch | Model inference and lightweight MLP fusion training |
| **Computer Vision** | OpenCV | Frame decoding, image pre-processing, and video rendering |
| **Landmark Tracking** | MediaPipe Face Mesh | 468-point 3D facial landmark mesh tracking |
| **Acoustic Alignment** | Wav2Vec2 | Speech forced-alignment and phoneme sequence extraction |
| **Audio Processing** | Librosa | Audio feature extraction (pitch contour, energy, prosody) |
| **Mathematical Engine** | SciPy | Dynamic Time Warping (DTW), signal correlation, EAR statistics |
| **Media Demuxing** | FFmpeg | High-speed video frame extraction and 16kHz audio demuxing |
| **API / Service** | FastAPI | Local REST API endpoint for forensic analyst dashboard integration |

---

## Offline Architecture Design

CM-DCC is explicitly designed to operate **locally and offline** on standard laptop-class hardware:
- **Zero Cloud Dependency:** No external API calls or internet connection required during inference.
- **CPU-Optimized Inference:** Signal extractors and lightweight MLP fusion are targeted for CPU-only execution without requiring high-end GPUs.
- **Air-Gapped Suitability:** Intended for deployment in sensitive or air-gapped forensic environments where network access is restricted.

*(Note: Air-gapped operational deployment has not yet been benchmarked or flight-tested).*

---

## Evaluation Plan

Proposed validation will be conducted using recognized public deepfake research benchmarks:
- **FaceForensics++ (FF++)**
- **Deepfake Detection Challenge (DFDC)**

### Planned Metrics
- **AUC-ROC** (Area Under the Receiver Operating Characteristic Curve)
- **Precision, Recall, & F1-Score**
- **False Positive Rate (FPR)** (Target: `< 5%`)
- **Processing Latency** (Target: `< 10s` per video clip on standard CPU)
- **Generalization Test:** Evaluation on unseen manipulation methods and novel generative architectures.

---

## Current Status

> **Project Status: Proposal / Pre-Prototype**

The repository currently documents the proposed architecture, methodology, threat model, evaluation strategy, and prototype roadmap. The complete source code implementation and benchmark results are planned for the prototype development phase.

---

## Proposed Roadmap

```
Phase 1: Pre-processing Pipeline (FFmpeg + Frame Standardizer)
  ↓
Phase 2: Signal Extraction Modules (Wav2Vec2 + MediaPipe Mesh + Librosa)
  ↓
Phase 3: Individual Consistency Scoring (Lip-Sync DTW + EAR Blink + Pose-Prosody)
  ↓
Phase 4: Lightweight MLP Fusion Layer (Multi-Signal Consensus Weighting)
  ↓
Phase 5: Explainable Report Generator (Structured JSON Output with Timestamps)
  ↓
Phase 6: Web & CLI Prototype Interface (FastAPI Service + Analyst Dashboard)
  ↓
Phase 7: Benchmark Evaluation & Ablation Study (FF++ & DFDC Datasets)
  ↓
Phase 8: CPU Optimization & Air-Gapped Deployment Packaging
```

For detailed phase breakdowns and acceptance criteria, see [docs/roadmap.md](file:///d:/cmdcc/CMDCC/docs/roadmap.md).

---

## Limitations & Technical Realities

To maintain scientific credibility and honest research expectations:
- **Natural Biological Variation:** Human physiological patterns (blink rates, speech emphasis, head gestures) naturally vary across individuals, emotional states, and speaking styles.
- **Potential for False Positives/Negatives:** Cross-modal inconsistency detectors can be affected by poor video lighting, extreme head turns, heavy audio background noise, or unnatural compression.
- **Experimental Validation Required:** The proposed tri-signal fusion hypothesis requires rigorous benchmark validation across diverse datasets to confirm generalization performance.
- **Decision-Support Scope:** CM-DCC is designed to assist human media-forensics analysts by surfacing evidence-backed anomaly flags, rather than serving as an unquestionable autonomous authority.

---

## Repository Navigation

- 📄 **[Documentation Hub](file:///d:/cmdcc/CMDCC/docs/architecture.md)** — Architectural specs, methodology, threat model, and evaluation plans.
- 🖼️ **[Presentation Slides](file:///d:/cmdcc/CMDCC/presentation/README.md)** — Official 5-slide Terrier Cyber Quest proposal deck (`cyber quest.pptx`).
- 💻 **[Source Code Layout](file:///d:/cmdcc/CMDCC/src/README.md)** — Modular source code blueprint for future implementation.
- 🧪 **[Testing Framework](file:///d:/cmdcc/CMDCC/tests/README.md)** — Test plan and validation suites.
- 📊 **[Dataset Guidelines](file:///d:/cmdcc/CMDCC/data/README.md)** — Licensing and dataset compliance instructions.
- 💡 **[Examples & Schema](file:///d:/cmdcc/CMDCC/examples/README.md)** — Explainable JSON report examples and CLI usage blueprints.

---

**Project Status:**  
🟡 **Proposal / Pre-Prototype**

**Next Milestone:**  
Build the minimum viable CM-DCC pipeline and validate the three-signal fusion approach on approved/public benchmark datasets.
