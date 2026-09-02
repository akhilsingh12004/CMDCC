# Detailed Methodology Specification — AI Kavach: CM-DCC

## Overview

This document details the mathematical, algorithmic, and signal processing methodology proposed for **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**. 

> [!IMPORTANT]
> **Methodology Status Note:**  
> The procedures described below represent the **proposed scientific methodology** designed for prototype implementation. Performance figures are target objectives, not finalized experimental results.

---

## 1. Video Preprocessing

Raw input video files are standardized to eliminate container variations and frame rate jitter:
- **Demuxing:** FFmpeg extracts video streams as raw RGB frame arrays and audio streams as 16kHz 16-bit mono PCM WAV files.
- **Framerate Standardization:** Videos are resampled to a constant 30 frames per second ($T_{\text{frame}} \approx 33.33\text{ ms}$).
- **Spatial Normalization:** Face bounding boxes are detected per frame and cropped with a 20% margin, resized to $256 \times 256$ pixels.

---

## 2. Audio Extraction

Audio signals are demuxed and preprocessed for feature extraction:
- **Sampling Rate:** Enforced 16,000 Hz single-channel audio.
- **Denoising:** Spectral subtraction and high-pass filtering (100 Hz cutoff) remove background hum and low-frequency rumble.
- **Framing:** Short-time windowing using Hann windows of length 25ms with 10ms hop size.

---

## 3. Phoneme Extraction

To map acoustic speech to visual mouth shapes:
- **Model:** Pre-trained **Wav2Vec2** acoustic model adapted for forced phoneme alignment.
- **Phoneme Classes:** Audio is aligned into standard International Phonetic Alphabet (IPA) phoneme classes (e.g., bilabials `/p/, /b/, /m/`, labiodentals `/f/, /v/`, vowels `/a/, /i/, /u/`).
- **Timestamping:** Each extracted phoneme $p_i$ is assigned explicit start timestamp $t_{\text{start}}$ and end timestamp $t_{\text{end}}$.

---

## 4. Facial Landmark Tracking

Facial motion tracking utilizes MediaPipe Face Mesh:
- **Landmark Density:** 468 3D facial points ($x, y, z$) tracked per frame.
- **Smoothing:** One-Euro filter applied to landmark coordinates to minimize frame-to-frame jitter without introducing phase lag.

---

## 5. Viseme Extraction

Mouth opening metrics are computed from lip landmarks:
- **Vertical Lip Distance ($D_v$):** Euclidean distance between upper lip inner landmark (13) and lower lip inner landmark (14).
- **Horizontal Lip Distance ($D_h$):** Distance between left mouth corner landmark (61) and right mouth corner landmark (291).
- **Mouth Aspect Ratio (MAR):** Computed as $MAR = \frac{D_v}{D_h}$.

---

## 6. Dynamic Time Warping (DTW) for Lip-Sync

To measure temporal agreement between acoustic phonemes and visual mouth openings:
- **Phoneme-to-Viseme Mapping:** Phonemes are mapped to expected viseme opening heights $V_{\text{exp}}(t)$.
- **Observed Viseme Metric:** Observed $MAR(t)$ trajectory extracted from video frames.
- **DTW Alignment:** Dynamic Time Warping aligns sequences $A = \{V_{\text{exp}}(1), \dots, V_{\text{exp}}(N)\}$ and $B = \{MAR(1), \dots, MAR(M)\}$ by minimizing alignment cost:
  $$D(N, M) = d(A_N, B_M) + \min \Big( D(N-1, M), D(N, M-1), D(N-1, M-1) \Big)$$
- **Score Assignment:** Normalized DTW warping cost serves as the **Lip-Sync Anomaly Score** ($S_{\text{lip}} \in [0, 1]$).

---

## 7. Blink Detection & Eye Aspect Ratio (EAR)

Blink dynamics are monitored per frame using eye landmark points:
- **EAR Calculation:** For left and right eye landmark sets:
  $$EAR = \frac{||p_2 - p_6|| + ||p_3 - p_5||}{2 ||p_1 - p_4||}$$
- **Blink Event Detection:** A blink event is flagged when $EAR < \tau_{\text{blink}}$ (typically $\tau \approx 0.21$) for at least 2 consecutive frames ($> 60\text{ ms}$).

---

## 8. Blink Distribution Modeling

Human blink patterns exhibit distinct statistical distributions:
- **Metrics Evaluated:**
  1. **Blink Rate:** Number of blinks per minute (normal: 12–20 blinks/min).
  2. **Inter-Blink Interval (IBI):** Time duration between consecutive blinks.
  3. **Blink Duration:** Duration of complete closing and opening cycle (normal: 100–400 ms).
- **Anomaly Scoring:** Observed IBI distributions are compared against natural Gaussian Mixture Models (GMM) of human blinking. Deviations yield the **Blink Anomaly Score** ($S_{\text{blink}} \in [0, 1]$).

---

## 9. Speech Prosody Extraction

Prosodic features reflect vocal emphasis and pitch contours:
- **Fundamental Frequency ($F_0$):** Extracted using Librosa's pYIN algorithm across 50ms frames.
- **Acoustic Energy ($E$):** Root Mean Square (RMS) energy computed per frame.
- **Prosody Stress Vector:** Combined envelope $P(t) = \alpha \cdot \hat{F_0}(t) + \beta \cdot \hat{E}(t)$.

---

## 10. Head Pose Extraction

Head gestures are tracked in 3D space:
- **PnP Pose Estimation:** Solved via OpenCV `solvePnP` using 6 key facial landmarks (nose tip, chin, eye corners, mouth corners) against a 3D canonical face model.
- **Euler Angles:** Extracted Pitch ($\theta_x$), Yaw ($\theta_y$), and Roll ($\theta_z$) per frame.
- **Angular Motion Velocity:** Computed as first derivative of Euler angles over time: $V_{\text{pose}}(t) = \sqrt{\dot{\theta}_x^2 + \dot{\theta}_y^2 + \dot{\theta}_z^2}$.

---

## 11. Pose–Prosody Correlation

Natural speech correlates vocal emphasis with micro head gestures:
- **Cross-Correlation Metric:** Normalized cross-correlation between acoustic prosody envelope $P(t)$ and head motion velocity $V_{\text{pose}}(t)$:
  $$R_{\text{pose-prosody}}(\tau) = \frac{\sum (P(t) - \bar{P})(V_{\text{pose}}(t + \tau) - \bar{V})}{\sigma_P \sigma_V}$$
- **Correlation Peak:** Maximum correlation within temporal lag window $\tau \in [-300\text{ms}, +300\text{ms}]$ yields the **Pose-Prosody Score** ($S_{\text{pose}} \in [0, 1]$).

---

## 12. Signal Normalization

Raw consistency scores are standardized:
- Min-Max scaling maps raw metric distances to $[0, 1]$ where $0$ indicates full multi-modal consistency and $1$ indicates severe anomaly/mismatch.
- Feature vector $V_{\text{norm}} = [S_{\text{lip}}, S_{\text{blink}}, S_{\text{pose}}]$ is constructed per 3-second temporal window.

---

## 13. MLP Fusion Engine

To combine multi-modal signals into a unified verdict:
- **Architecture:** 3-layer Multi-Layer Perceptron (Input: 3 features $\rightarrow$ Hidden 1: 16 nodes (ReLU) $\rightarrow$ Hidden 2: 8 nodes (ReLU) $\rightarrow$ Output: 1 Sigmoid node).
- **Consensus Rule:** The MLP is trained to learn non-linear weighting across signals (e.g., severe lip-sync anomaly can trigger high suspicion even if blink dynamics appear normal).
- **Final Confidence Score:** $C_{\text{auth}} \in [0.0, 1.0]$.

---

## 14. Explainable Report Generation

The output engine translates normalized scores into human-readable forensic evidence:
- **Thresholding:** Signal flags marked as `NORMAL` ($S < 0.4$), `SUSPICIOUS` ($0.4 \le S < 0.7$), or `ANOMALOUS` ($S \ge 0.7$).
- **Mismatch Window Extraction:** Continuous temporal segments exceeding threshold are extracted with start/end timestamps and root-cause explanations.
- **JSON Formatting:** Outputs standardized JSON report for forensic analysts.
