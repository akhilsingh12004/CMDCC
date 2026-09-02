# Source Code Architecture Blueprint — AI Kavach: CM-DCC

## Overview

This directory is reserved for the modular Python implementation of **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**. 

> [!IMPORTANT]
> **Pre-Prototype Status:**  
> The codebase implementation is scheduled for the prototype development phase following proposal review. To preserve engineering integrity, no stub functions or fake implementations are committed during this proposal phase.

---

## Planned Source Module Directory Layout

```
src/
├── preprocessing/     # Video demuxing, audio extraction & frame standardization
├── audio/             # Acoustic feature extraction & Wav2Vec2 phoneme alignment
├── visual/            # MediaPipe 468-point facial mesh tracking & viseme metrics
├── sync/              # Dynamic Time Warping (DTW) lip-sync alignment engine
├── blink/             # Eye Aspect Ratio (EAR) calculation & blink interval modeling
├── pose/              # 3D Head pose estimation & pose-prosody cross-correlation
├── fusion/            # Multi-signal MLP ensemble weighting & consensus scoring
├── reporting/         # Forensic JSON report generator & timestamped evidence builder
├── api/               # FastAPI local service REST endpoints & dashboard routes
└── utils/             # Helper routines, configuration loaders & logging utilities
```

---

## Module Blueprint & Planned Responsibilities

### 1. `src/preprocessing/`
- `demuxer.py`: Invokes FFmpeg subprocesses to extract uncompressed video frames and 16kHz PCM WAV audio.
- `standardizer.py`: Enforces fixed 30fps frame rates and resizes video frames to uniform spatial dimensions.

### 2. `src/audio/`
- `phoneme_extractor.py`: Wraps Wav2Vec2 acoustic model to generate phoneme sequence arrays with millisecond timestamps.
- `prosody_extractor.py`: Extracts fundamental frequency ($F_0$) contours and acoustic energy envelopes using Librosa.

### 3. `src/visual/`
- `mesh_tracker.py`: Runs MediaPipe Face Mesh to extract 468 3D facial landmark coordinates per frame.
- `viseme_extractor.py`: Computes inner/outer lip Euclidean distances and Mouth Aspect Ratio (MAR).

### 4. `src/sync/`
- `dtw_aligner.py`: Implements Dynamic Time Warping (DTW) between audio phonemes and visual viseme trajectories to calculate alignment distance scores.

### 5. `src/blink/`
- `ear_calculator.py`: Computes Eye Aspect Ratio (EAR) per eye across facial mesh landmarks.
- `blink_model.py`: Detects discrete blinks and models inter-blink interval (IBI) distributions against natural human profiles.

### 6. `src/pose/`
- `pose_estimator.py`: Solves Perspective-n-Point (PnP) head pose estimation to output Pitch, Yaw, and Roll Euler angles.
- `prosody_correlator.py`: Computes normalized cross-correlation between head motion angular velocity and speech energy peaks.

### 7. `src/fusion/`
- `mlp_fusion.py`: PyTorch module implementing 3-layer MLP ensemble that combines normalized consistency scores into an overall authenticity confidence score.

### 8. `src/reporting/`
- `json_builder.py`: Formats analysis results, modality anomaly flags, and timestamped mismatch windows into structured forensic JSON.

### 9. `src/api/`
- `main.py`: FastAPI application exposing local REST API endpoints (`/api/v1/analyze`).
- `routes.py`: API route handlers for media upload, analysis status polling, and report retrieval.

### 10. `src/utils/`
- `config.py`: Central configuration manager for model thresholds and processing parameters.
- `logger.py`: Structured logging handler for local execution diagnostics.
