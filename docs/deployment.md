# Deployment & Integration Architecture — AI Kavach: CM-DCC

## Overview

This document details the **intended deployment architecture** for **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**.

> [!NOTE]
> **Proposed Deployment Model:**  
> The deployment topologies described below represent **proposed integration models** designed for future prototype realization. System deployment packaging is planned for later roadmap phases.

---

## High-Level Deployment Flow

```
Input Video File
       ↓
Local CM-DCC FastAPI Service (Localhost / Docker)
       ↓
Signal Analysis & MLP Fusion Engine
       ↓
Structured Forensic JSON Report
       ↓
Analyst Dashboard / Media Verification Workflow
```

---

## 1. Local / Air-Gapped Service Architecture

CM-DCC is designed as a lightweight, containerized local microservice executing entirely offline:

```
┌─────────────────────────────────────────────────────────────┐
│                    Local Host Environment                   │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │               FastAPI Local Service                   │  │
│  │                                                       │  │
│  │   POST /api/v1/analyze                                │  │
│  │   GET  /api/v1/health                                 │  │
│  │   GET  /api/v1/reports/{report_id}                    │  │
│  └─────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│                            v                                │
│  ┌───────────────────────────────────────────────────────┐  │
│  │               CM-DCC Core Engine                      │  │
│  │   [FFmpeg Demux] ──> [PyTorch / SciPy / MediaPipe]    │  │
│  └─────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│                            v                                │
│  ┌───────────────────────────────────────────────────────┐  │
│  │             Forensic JSON Report Store                │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Containerized Deployment Strategy (Docker)

To simplify environment installation on analyst workstations without external dependency conflicts:
- **Base Image:** Minimal Python 3.10 slim Linux container (`python:3.10-slim`).
- **Bundled Binaries:** Pre-installed FFmpeg binaries and statically compiled OpenCV/MediaPipe dynamic libraries.
- **Model Weights:** Pre-packaged local weights for Wav2Vec2 and trained MLP fusion stored within the container image (`/app/models/`).
- **Resource Limits:** CPU-throttled execution settings (e.g., 4 CPU cores, 8GB RAM limit) allowing background processing on standard laptop hardware.

---

## 3. Integration into Forensic Workflows

CM-DCC supports integration into media-monitoring and forensic triage pipelines through three interfaces:

1. **Local REST API (FastAPI):** Exposes programmatic endpoints for automated file processing scripts.
2. **Command Line Interface (CLI):** Provides a direct batch-processing CLI tool for terminal-based forensic analysts.
3. **Analyst Dashboard:** Simple local web interface displaying timestamped mismatch evidence and signal radar charts.

---

## 4. Operational Requirements

- **Operating System:** Linux (Ubuntu 22.04 LTS), macOS, or Windows 11 with Docker Desktop / WSL2.
- **Hardware Footprint:** 4 Core CPU, 8GB RAM minimum (16GB recommended), 10GB disk space for container image and models.
- **Network Interface:** Offline / Loopback only (`127.0.0.1`). External network connections disabled.
