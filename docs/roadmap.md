# Development Roadmap & MVP Milestones — AI Kavach: CM-DCC

## Overview

This roadmap details the planned engineering phases, Minimum Viable Product (MVP) milestones, and acceptance criteria for **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**.

---

## Roadmap Overview

```
Phase 1: Pre-Processing Pipeline ──────────────> MVP-1 & MVP-2
Phase 2: Signal Extractors & Scoring ──────────> MVP-3, MVP-4 & MVP-5
Phase 3: Multi-Signal Fusion & Reporting ───────> MVP-6 & MVP-7
Phase 4: Interface & Evaluation ───────────────> MVP-8 & MVP-9
```

---

## Detailed MVP Milestones & Acceptance Criteria

### MVP-1: Video Ingestion Pipeline
- **Description:** Basic file validation, container demuxing, and frame decoding.
- **Acceptance Criteria:**
  - Ingest MP4/MKV video files locally via FFmpeg.
  - Successfully decode raw RGB frames and extract 16kHz WAV audio.
  - Output standardized resolution (1080p/720p) and 30fps stream.

### MVP-2: Stream Isolation & Landmark Extraction
- **Description:** Audio feature extraction and 3D facial landmark mesh tracking.
- **Acceptance Criteria:**
  - Track 468 3D facial mesh points per frame using MediaPipe Face Mesh.
  - Isolate lip contour landmarks and compute vertical/horizontal opening metrics.
  - Extract acoustic energy and pitch contours via Librosa.

### MVP-3: Lip-Sync Consistency Scoring
- **Description:** Forced phoneme alignment and Dynamic Time Warping (DTW) lip-sync engine.
- **Acceptance Criteria:**
  - Extract acoustic phoneme sequences using Wav2Vec2.
  - Map phonemes to expected viseme opening heights.
  - Compute normalized DTW alignment distance score $S_{\text{lip}} \in [0, 1]$.

### MVP-4: Blink Dynamics Scoring
- **Description:** Eye Aspect Ratio (EAR) calculation and inter-blink interval modeling.
- **Acceptance Criteria:**
  - Compute EAR per frame across left and right eye landmark subsets.
  - Detect discrete blink events and compute inter-blink interval (IBI) distribution.
  - Compute blink anomaly score $S_{\text{blink}} \in [0, 1]$.

### MVP-5: Pose–Prosody Correlation Scoring
- **Description:** 3D Head pose estimation and speech prosody cross-correlation.
- **Acceptance Criteria:**
  - Solve PnP head pose estimation to extract Pitch, Yaw, Roll Euler angles.
  - Calculate cross-correlation between acoustic prosody peaks and head angular velocity.
  - Compute pose-prosody correlation score $S_{\text{pose}} \in [0, 1]$.

### MVP-6: Multi-Signal Fusion Layer
- **Description:** Lightweight MLP ensemble combining signal-agreement scores.
- **Acceptance Criteria:**
  - Normalize and vectorize consistency scores $V = [S_{\text{lip}}, S_{\text{blink}}, S_{\text{pose}}]$.
  - Train 3-layer MLP fusion model to assign non-linear consensus confidence score $C_{\text{auth}}$.
  - Ensure no single modality unilaterally dictates final confidence.

### MVP-7: Explainable Forensic JSON Report
- **Description:** Automated forensic report generator with timestamped mismatch evidence.
- **Acceptance Criteria:**
  - Identify continuous temporal segments exceeding anomaly thresholds.
  - Generate validated JSON report detailing overall verdict, confidence, individual signal flags, and timestamped mismatch windows.

### MVP-8: Local Web & CLI Prototype Interface
- **Description:** FastAPI service backend and forensic analyst dashboard UI.
- **Acceptance Criteria:**
  - Provide REST API endpoints (`/api/v1/analyze`).
  - Render local web dashboard displaying video player, radar chart of signal scores, and interactive timestamp jump buttons.

### MVP-9: Benchmark Evaluation & Ablation Validation
- **Description:** Experimental validation on public benchmark corpora (FaceForensics++, DFDC).
- **Acceptance Criteria:**
  - Execute full evaluation across test splits.
  - Complete 7-configuration ablation study matrix.
  - Validate performance targets (AUC $\ge 0.90$, FPR $< 5\%$, Latency $< 10\text{s}$).
