# Testing & Validation Strategy — AI Kavach: CM-DCC

## Overview

This directory is designated for the test suite for **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**.

> [!NOTE]
> **Testing Blueprint:**  
> Unit, integration, and signal assertion tests will be developed concurrently with source modules during the prototype development phase using `pytest`.

---

## Planned Testing Structure

```
tests/
├── unit/
│   ├── test_preprocessing.py   # FFmpeg demuxing & frame standardization tests
│   ├── test_phonemes.py        # Wav2Vec2 phoneme extraction timestamp verification
│   ├── test_mesh_tracker.py    # MediaPipe 468-point landmark tracking accuracy
│   ├── test_dtw_aligner.py     # Dynamic Time Warping alignment metric stability
│   ├── test_ear_calculator.py  # Eye Aspect Ratio calculation on synthetic eye shapes
│   └── test_mlp_fusion.py      # PyTorch MLP fusion tensor shapes and bounds
├── integration/
│   ├── test_pipeline_flow.py   # End-to-end processing pipeline execution test
│   └── test_api_endpoints.py   # FastAPI endpoint payload and status code validation
└── fixtures/
    └── mock_data.py            # Synthetic feature matrices & mock JSON schemas
```

---

## Test Categories & Acceptance Criteria

### 1. Unit Tests (`pytest`)
- **Signal Boundary Validation:** Verify that all signal anomaly scores ($S_{\text{lip}}, S_{\text{blink}}, S_{\text{pose}}$) remain bounded within $[0.0, 1.0]$.
- **EAR Metric Precision:** Validate EAR calculation against known geometric eye landmarks.
- **DTW Alignment Robustness:** Ensure DTW cost computation handles audio/video duration mismatches gracefully.

### 2. Integration Tests
- **End-to-End Execution:** Test local pipeline execution on short synthetic 5-second test videos.
- **API Response Verification:** Validate that `POST /api/v1/analyze` returns HTTP 200 with valid explainable JSON reports matching schema rules.

### 3. Execution Command (Planned)
```bash
# Run complete test suite (planned for prototype phase)
pytest tests/ --verbose --cov=src
```
