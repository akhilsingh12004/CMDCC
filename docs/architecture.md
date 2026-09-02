# Architecture Specification — AI Kavach: CM-DCC

## Overview

**AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)** is designed as an explainable, multi-signal verification architecture for defence-briefing-style media. The system operates on the core principle that synthetic media generators frequently fail to synchronize physiological and behavioral signals across different modalities (audio speech, visual mouth movement, eye blink dynamics, and speech prosody vs. head gesture correlation).

This document outlines the detailed system architecture, data flow, component interactions, hardware targets, and offline operational model.

---

## High-Level Architecture Diagram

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

---

## Component Architecture Breakdown

### 1. Ingestion & Pre-Processing Subsystem
- **Video Demuxer:** Ingests container formats (MP4, MKV, AVI) and extracts raw uncompressed video frame sequences alongside 16kHz single-channel PCM WAV audio streams using FFmpeg bindings.
- **Frame Standardizer:** Resizes video frames to uniform resolution (e.g., 1080p / 720p) and enforces fixed framerates (30 fps) to standardize temporal calculations.
- **Audio Normalizer:** Performs RMS volume normalization and noise suppression to stabilize downstream acoustic feature extraction.

### 2. Audio Processing Branch
- **Phoneme Extractor (Wav2Vec2):** Utilizes a lightweight acoustic model to convert the 16kHz audio stream into a temporal sequence of phonemes with precise start/end timestamps. Tuned to accommodate regional speech accents.
- **Prosody Extractor (Librosa):** Computes pitch contours ($F_0$) via autocorrelation/YIN algorithm and extracts RMS energy dynamics across sliding 50ms windows.

### 3. Visual & Landmark Tracking Branch
- **468-Point Mesh Tracker (MediaPipe Face Mesh):** Tracks 3D facial landmarks per frame in real time.
- **Viseme Geometry Isolator:** Extracts subset landmarks corresponding to inner/outer lip contours (e.g., landmarks 61, 291, 0, 17) to measure vertical and horizontal mouth opening dimensions.
- **Eye Aspect Ratio (EAR) Calculator:** Extracts 6 eye contour landmarks per eye to compute instantaneous EAR values.
- **Head Pose Estimator:** Solves Perspective-n-Point (PnP) using 3D facial mesh points against a canonical 3D head model, outputting 3D Euler angles (Pitch, Yaw, Roll).

### 4. Cross-Modal Signal Analysis Engine
- **Lip-Sync DTW Engine:** Computes Dynamic Time Warping (DTW) distance matrix between phonemes (audio) and viseme opening metrics (visual), measuring alignment error over sliding temporal windows.
- **Blink Dynamics Analyzer:** Evaluates EAR trajectories against natural human blink profiles (duration, velocity ratio, inter-blink interval distribution).
- **Pose–Prosody Correlator:** Calculates normalized cross-correlation between acoustic energy/pitch peaks and 3D head motion angular velocities.

### 5. Multi-Signal Fusion Engine
- **Normalizer & Vector Assembler:** Standardizes raw signal anomaly scores into normalized consistency vectors $V = [S_{\text{lip}}, S_{\text{blink}}, S_{\text{pose}}]$.
- **Lightweight MLP Ensemble:** A multi-layer perceptron trained to weigh signal-agreement metrics and assign non-linear consensus confidence scores.

### 6. Explainability & Output Generator
- **Anomaly Window Locator:** Identifies specific timestamp ranges where one or more modal consistency scores fall below baseline thresholds.
- **JSON Report Builder:** Formats final verdict, confidence score, individual modal flags, and timestamped mismatch evidence into structured JSON.

---

## Offline & Air-Gapped Deployment Model

```
┌───────────────────────────────────────────────────────────┐
│               Air-Gapped Laptop Environment               │
│                                                           │
│  ┌──────────────┐     ┌────────────────┐     ┌─────────┐  │
│  │ Briefing Video│ --> │ CM-DCC Service │ --> │  JSON   │  │
│  │ File (Input) │     │ (FastAPI Local)│     │ Report  │  │
│  └──────────────┘     └────────────────┘     └─────────┘  │
│                               │                           │
│                               v                           │
│                      ┌─────────────────┐                  │
│                      │Analyst Dashboard│                  │
│                      └─────────────────┘                  │
└───────────────────────────────────────────────────────────┘
```

The system is designed for complete standalone operation:
- **Zero Internet Access Required:** All models, weights, and dependencies reside on local storage.
- **Resource Target:** Standard laptop-class CPU (e.g., Intel Core i7 / AMD Ryzen 7, 16GB RAM) without requiring dedicated discrete GPUs.
- **Target Processing Latency:** `< 10 seconds` per 15-second video clip.
