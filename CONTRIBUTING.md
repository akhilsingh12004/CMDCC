# Contributing Guidelines — AI Kavach: CM-DCC

Thank you for your interest in contributing to **AI Kavach — Cross-Modal Deepfake Consistency Checker (CM-DCC)**. We welcome research contributions, code improvements, documentation enhancements, and bug reports.

> [!IMPORTANT]
> **Proposal / Pre-Prototype Notice:**  
> CM-DCC is currently in the **Proposal / Pre-Prototype phase** for Terrier Cyber Quest 2026. Contributions during this stage focus on refining architectural documentation, feature extraction methodologies, evaluation plans, and experimental setup scripts.

---

## 1. Code of Conduct & Responsible Research

All contributors must adhere to ethical AI and cybersecurity research standards:
- **Defensive Scope Only:** Tools developed under CM-DCC are intended exclusively for deepfake detection, forensic analysis, and defense media verification.
- **No Synthetic Deepfake Generation Tools:** Do not submit code designed to generate, refine, or enhance adversarial deepfakes.
- **Data Compliance:** Do not commit audio, video, or image datasets to the repository. Reference public benchmarks (e.g., FaceForensics++, DFDC) via standard download scripts or documentation links.

---

## 2. Development Workflow

### Branch Naming Conventions
Use descriptive branch names prefixed with the relevant topic:
- `feature/` — New feature extraction or modular capability (e.g., `feature/dtw-viseme-extractor`)
- `docs/` — Documentation updates or methodology papers (e.g., `docs/methodology-update`)
- `fix/` — Bug fixes or script patches (e.g., `fix/ffmpeg-demux-issue`)
- `refactor/` — Code structural improvements without altering functionality

### Pull Request (PR) Process
1. Fork the repository and create your feature branch from `main`.
2. Ensure all proposed changes are thoroughly documented and formatted.
3. Verify that markdown files pass standard linting and Mermaid syntax checks.
4. Open a Pull Request against `main` with a clear description of:
   - Purpose of the change
   - Related issue or milestone (refer to [docs/roadmap.md](file:///d:/cmdcc/CMDCC/docs/roadmap.md))
   - Verification steps performed
5. Submit PR for code review by the repository maintainers.

---

## 3. Code Quality Standards

- **Language:** Python 3.10+
- **Style Guide:** Adhere to PEP 8 formatting conventions.
- **Type Annotations:** Use Python type hints (`typing`) for all function signatures.
- **Docstrings:** Use Google-style docstrings for modules, classes, and public functions.
- **No Hardcoded Paths:** Always use relative paths or environment variables for configuration.

---

## 4. Documentation & Research Writing

- Maintain clear distinction between **proposed methods** and **experimental results**.
- Avoid marketing claims or unverified performance numbers.
- Ensure all diagrams use dark slate cybersecurity themes consistent with existing visuals.

---

## 5. Security & Vulnerability Reporting

If you discover a security vulnerability or sensitive oversight, please review our [SECURITY.md](file:///d:/cmdcc/CMDCC/SECURITY.md) guidelines and report it responsibly rather than opening a public issue.
