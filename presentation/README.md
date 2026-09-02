# Presentation & Proposal Slides — AI Kavach: CM-DCC

## Overview

This directory stores the official proposal slide deck for **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)** submitted for the **Terrier Cyber Quest 2026** competition under the AI Kavach track.

---

## File Deliverable

- **[`cyber quest.pptx`](file:///d:/cmdcc/CMDCC/presentation/cyber%20quest.pptx):** Official 5-slide Terrier Cyber Quest proposal presentation deck.

---

## Slide Deck Overview

| Slide | Title | Core Content |
| :--- | :--- | :--- |
| **Slide 1** | **Introduction, Ideation & Brief Description** | Problem statement framing single-signal detector failures; proposed CM-DCC cross-signal validation idea; solution overview designed for defence briefing verification. |
| **Slide 2** | **Detailed Methodology** | 3-stage flow: (1) Signal Extraction (16kHz audio + 468-point facial mesh), (2) Consistency Analysis (Lip-Sync DTW, Blink EAR, Pose-Prosody correlation), (3) Fusion & Explanation (Weighted MLP ensemble & JSON report). |
| **Slide 3** | **End-to-End Detection Pipeline** | Visual architecture flowchart detailing offline pipeline flow from raw briefing video input down to evidence-backed anomaly report. Tech stack highlights (Wav2Vec2, MediaPipe, Librosa, PyTorch, OpenCV, FastAPI). |
| **Slide 4** | **Salient Features & Novelty** | Comparison table highlighting key USPs: Tri-modal cross-signal validation vs single-signal artifact detectors; Explainable JSON output vs black-box scores; Fully offline air-gapped deployment vs cloud dependence; Regional accent phoneme tuning. |
| **Slide 5** | **Deliverables & Target Metrics** | Target performance benchmarks ($\ge 90\%$ Detection Accuracy, $< 5\%$ FPR, $< 10\text{s}$ Inference Time, $100\%$ Evidence Backed); Scope of Grand Finale live demonstration; CPU-only resource footprint on single laptop hardware. |
