# Cybersecurity Threat Model — AI Kavach: CM-DCC

## Overview

As generative AI video synthesis technologies advance, adversarial actors gain the capability to produce highly convincing synthetic video and audio content. In high-stakes defence and national security contexts, manipulated video media poses severe operational, strategic, and informational risks.

**AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)** is designed to operate within a media-forensics security architecture. This document outlines the threat landscape, attack vectors, system boundaries, security objectives, and operational assumptions.

---

## 1. Threat Actors

CM-DCC models threats from three primary adversary profiles:

| Threat Actor | Capabilities & Motivation | Primary Objective |
| :--- | :--- | :--- |
| **Adversarial Deepfake Generators** | State-of-the-art generative pipelines (Wav2Lip, SadTalker, LivePortrait, Sora variants) optimized to bypass spatial artifact detectors. | Produce visually flawless synthetic videos with minimal pixel-level artifacts. |
| **Misinformation Operators** | Disinformation campaign managers operating across messaging platforms, social media, and broadcast channels. | Distribute manipulated commander briefings to induce panic, confusion, or operational delay. |
| **Malicious Content Creators** | Low-to-mid tier threat actors using accessible open-source dubbing or face-swapping tools. | Fabricate unauthorized statements or falsify leadership media for deception. |

---

## 2. Threat Scenarios & Attack Vectors

### Scenario A: Fabricated Commander Briefing
- **Vector:** An adversary generates a synthetic video of a military commander issuing false operational orders or strategic announcements.
- **Attack Characteristics:** Visual appearance is high quality, but spoken audio is synthesized independently and dubbed onto an existing video template, creating subtle lip-sync and prosody mismatches.

### Scenario B: Audio Replacement / Statement Manipulation
- **Vector:** An authentic video clip of a defense official is modified by swapping the audio track with synthesized speech altering specific operational details.
- **Attack Characteristics:** Facial pose and background remain authentic, but audio phonemes disagree with original visual lip viseme trajectories.

### Scenario C: Complete Generative Avatar Synthesis
- **Vector:** End-to-end synthetic video generation creating a virtual persona.
- **Attack Characteristics:** Viseme movement may be synchronized via AI lip-sync models, but eye blinking dynamics (EAR) and pose-prosody head motion correlation are completely unnatural or missing.

---

## 3. Attack Surface & System Boundaries

```
[ External Media Sources ] ──(Received Video File)──> [ CM-DCC System Boundary ]
                                                             │
                                                             ▼
                                                    [ Pre-Processing ]
                                                             │
                                                             ▼
                                                    [ Signal Extraction ]
                                                             │
                                                             ▼
                                                    [ MLP Fusion Engine ]
                                                             │
                                                             ▼
                                                    [ Forensic JSON Report ]
                                                             │
                                                             ▼
                                                    [ Human Analyst Triage ]
```

### Attack Surfaces Evaluated
1. **Input Video Files:** Submitted MP4/MKV video files (potential for malformed headers or container exploits).
2. **Audio Stream Extraction:** Demuxed audio channels passed to acoustic feature extractors.
3. **Analyst Workflow Integration:** Verification reports delivered to human forensic analysts.

---

## 4. Security Objectives

CM-DCC establishes four primary defensive security objectives:

1. **Cross-Modal Discrepancy Detection:** Identify physical and physiological disagreements between audio speech, lip visemes, blink dynamics, and head motion regardless of visual surface polish.
2. **Generator-Agnostic Resilience:** Maintain detection efficacy against novel or unseen deepfake generation pipelines by evaluating fundamental physical laws of speech and physiology rather than memorizing generator-specific artifacts.
3. **Tamper-Evident Explainability:** Provide evidence-backed timestamped mismatch windows to allow forensic analysts to rapidly inspect flagged video segments.
4. **Air-Gapped Operational Security:** Ensure the verification pipeline runs entirely offline to prevent leakage of unverified or sensitive media to external cloud services.

---

## 5. System Scope & Human Analyst Triage

> [!WARNING]
> **Triage Tooling, Not Autonomous Authority:**  
> CM-DCC is designed as a **media-forensics triage and decision-support tool**. It automatically processes incoming media files, flags suspicious cross-modal discrepancies, and provides structured evidence for human review. It is **not** an autonomous authority that executes automated decisions without human oversight. Final forensic determination remains the responsibility of qualified human specialists.
