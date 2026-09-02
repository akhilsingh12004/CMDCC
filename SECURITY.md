# Security Policy & Responsible Use — AI Kavach: CM-DCC

## 1. Intended Defensive Scope

**AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)** is a research project designed for defensive media verification, support of defense media-forensics analysts, and combatting audio-visual manipulation in leadership briefings and public communications.

> [!WARNING]
> **Human-in-the-Loop Requirement:**  
> CM-DCC is engineered as an **explainable triage and decision-support tool**, not an autonomous or unquestionable authority. Model outputs, consistency scores, and anomaly reports must be validated by qualified human media-forensics analysts before taking official operational or policy decisions.

---

## 2. Responsible Data Handling & Privacy

- **No Operational / Classified Data:** Developers and researchers must **never** upload, test with, or commit real military, operational, or private classified media to public repositories or unencrypted environments.
- **Approved Benchmark Datasets:** All development, prototype testing, and benchmark evaluations must rely exclusively on synthetic or publicly available datasets (e.g., FaceForensics++, DFDC, VoxCeleb) accessed under official terms of use.
- **Local / Air-Gapped Operation:** The proposed CM-DCC architecture is designed for offline execution to eliminate third-party cloud data exposure or network transit risks.

---

## 3. Vulnerability Disclosure Policy

We take security and ethical research seriously. If you discover a security vulnerability, unintended weakness in signal extraction, or potential data privacy concern within this repository, please notify the research team responsibly.

### Reporting Procedure
1. Email details of the vulnerability to the project maintainers (or create a private repository security advisory).
2. Include:
   - Description of the vulnerability or flaw.
   - Steps to reproduce or proof-of-concept setup.
   - Potential impact on the system or analysis workflow.
3. Allow up to 48 hours for initial acknowledgment before taking further public action.

---

## 4. Misuse & Ethical Boundaries

The authors and contributors explicitly prohibit the use of CM-DCC research, code, or documentation for:
- Reverse-engineering adversarial deepfakes to evade forensic detection.
- Unconsented surveillance or unauthorized processing of private media.
- Defamatory or deceptive media manipulation.
