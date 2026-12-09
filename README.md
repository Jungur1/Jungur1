# Jun Hyuk Won (원준혁)

**Electrical Engineering Track @ Korea University** (Division of Interdisciplinary Studies)  
Building across **Quantum Hardware & FPGA/Verilog** and **AI-Native Production Web Apps**.  
Currently interested in **optimization with quantum information technology and actually building it** — from qubit chip layout to FPGA control (learning Qiskit Metal & QICK).

- **Portfolio (Live)**: https://jungur1.github.io/jungur1-portfolio/
- **Playable FPGA 3D Aim Trainer (Bit-Exact Sim)**: https://jungur1.github.io/jungur1-portfolio/demos/fpga-aim-trainer/
- **Instant Live Demo (120m Study Ledger PWA)**: https://jungur1.github.io/jungur1-portfolio/demos/study-ledger/
- **HFSS 4Q Ring EM Cross-Verification Report (PDF)**: https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_4Q_CrossVerification_Report_2026.pdf
- **HFSS 2Q CSDTC Redesign Report (PDF)**: https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_HFSS_Report_2026.pdf
- **Ansys-Free CSDTC Analysis Repo**: https://github.com/Jungur1/csdtc-qubit-coupler-analysis
- **Contact**: [won050203@korea.ac.kr](mailto:won050203@korea.ac.kr)

---

## Featured Systems

### 1. FPGA 3D Aim Trainer — Frameless 60 fps Raycasting RTL & Bit-Exact Web Sim
- **Playable Demo**: https://jungur1.github.io/jungur1-portfolio/demos/fpga-aim-trainer/ · **Repo**: https://github.com/Jungur1/fpga-3d-aim-trainer
- **Stack**: Verilog HDL (Spartan-7 `xc7s75`), Xilinx Vivado, Yosys CXXRTL, Python Golden Model, Browser JS Simulator
- **Highlights**:
  - Frameless 800-column real-time 3D DDA raycasting at **33.33 MHz, 60 fps** with 4 game modes and full board peripherals (TFT, Text LCD, 7-seg, LED, RGB, piezo, stepper motor, UART).
  - Synthesized via Yosys 7-series: **6.2K LUT, 2K FF, 28 DSP48E1, 1 RAMB36, 0 latches**.
  - Verified bit-exact across **384,000 pixels (0 mismatches)** between CXXRTL, Python golden model, and browser simulator, plus a **100M-cycle (172-frame)** automated gameplay verification (3/3 hits, UART checksum pass).

### 2. Duet — Student Council Handover Portal
- **Live**: https://duet-handover.vercel.app *(repository kept private for internal council data)*
- **Stack**: Vercel, Firebase Auth (Custom Token), Cloud Firestore RBAC, JavaScript, Automated E2E & Security Checks
- **Role**: Solo end-to-end build in collaboration with AI coding agents — product planning, frontend UI, Firestore role-based access control (`firestore.rules`), security/E2E verification gates, and production deployment.

### 3. Study Hub — Dual-Engine AI Desktop Study App
- **Repo**: https://github.com/Jungur1/study-hub
- **Stack**: Python, Claude Code CLI (`claude -p`), Gemini API, `KUrowser` LMS Sync, WebView UI
- **Highlights**:
  - Integrates with [`KUrowser`](https://github.com/leetae9yu/KUrowser) to sync university LMS materials without duplication (`sync_state.json`).
  - Runs a dual-engine AI pipeline (Claude Code + Gemini) that reads PDF figures/equations and generates 3-tier exam notes (core summary, Python-verified practice problems, 1-page cheat sheet).
  - Follow-up **Study Hub v3** (in development): local-first semester workspace with a deterministic GPA/risk engine (no LLM guessing) and a zero-CDN offline mobile PWA.

### 4. Superconducting Qubit Coupler (CSDTC) Electromagnetic Redesign & 4Q Ring Audit
- **Repo (Ansys-Free)**: https://github.com/Jungur1/csdtc-qubit-coupler-analysis · **Reports**: [4Q Cross-Verification PDF](https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_4Q_CrossVerification_Report_2026.pdf) · [2Q Redesign PDF](https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_HFSS_Report_2026.pdf)
- **Context**: Korea University Quantum Society (`QUICK`) — Transmon Pad & Junction Modeling
- **Stack**: Ansys HFSS (Eigenmode / 5-port BBQ / EPR), Q3D, 12-Mode RSPT2, Python (`SciPy`, `NumPy`, `pytest`)
- **Highlights**:
  - Reproduced the capacitively shunted double-transmon coupler (Li et al., arXiv:2503.03053) 2Q+coupler cell and diagnosed a 3.5x static-vs-full-wave `ZZ` crosstalk degradation caused by ground-return coupling (`C12 < 0`).
  - Engineered a fabricable CPW + airbridge + TSV redesign (`cpw_retuned`) achieving **5-port BBQ `-39.6 kHz` / EPR `-38.7 kHz`** (0.9 kHz agreement), dressed modes within **0.15%**, **100% `|ZZ| ≤ 50 kHz`** across a ±5% sweep, **−17.1 dB** return-current reduction, **1,395× ON/OFF** (`Φ=0` vs `Φ=0.5`), and **99.66% CZ fidelity (172.4 ns)**.
  - Independently cross-verified the team's 4Q full-ring baseline (`HFSS_4th`) using a 12-mode additive dressed RSPT2 solver and 6 HFSS + 1 Q3D controlled runs: caught a diagonal `Q2–Q4 01–12` near-collision and showed **8 planar airbridges + central TSV** achieve neighbor idle `|ZZ| = 18.43–35.05 kHz`, diagonal `Q2–Q4 −0.248 kHz` (**208× suppression**), spectator shift `≤ 0.091 kHz`, and 4-edge **CZ 99.45–99.71% (119–297 ns)**.

---

## Rapid AI & Web Prototypes

| Project | Summary | Links |
| :--- | :--- | :--- |
| **120m Study Ledger (PWA)** | Swiss Editorial offline-first focus timer & daily study ledger (zero-dependency PWA) | [Live Demo](https://jungur1.github.io/jungur1-portfolio/demos/study-ledger/) · [Repo](https://github.com/Jungur1/study-ledger-pwa) |
| **VerifyLab (검산노트)** | STEM mock-exam generator: Gemini drafts problems, an isolated Python/SymPy sandbox executes every `assert` and auto-repairs failures | *Private repo* |
| **AI Quota Widget** | Android home-screen widget showing remaining Claude / Antigravity quota like a battery (Kotlin + PC bridge via private Gist) | *Private repo* |
| **AI-Native Hackathon Starter Kit** | Starter for the KU × HASHED AI Native Hackathon (Dec 2026, 2-person team): try-it-now Next.js 16 presets, Vercel Analytics & feedback widget | [Live Starter](https://ku-hashed-hackathon-2026.vercel.app) |
| **KakaoTalk Morning Weather Bot** | Serverless 07:30 KST weather & fine-dust briefing via GitHub Actions + Kakao REST API | [Repo](https://github.com/Jungur1/kakao-weather-bot) |
| **Personal Portfolio Site** | Swiss Editorial portfolio showcasing playable demos, HFSS figures & architecture diagrams | [Live Site](https://jungur1.github.io/jungur1-portfolio/) · [Repo](https://github.com/Jungur1/jungur1-portfolio) |

---

## Leadership & Activities

| Role | Organization | Period |
| :--- | :--- | :--- |
| **President** | Duet — 18th Student Council, Division of Interdisciplinary Studies (Class D) | 2025.12 – 2026 |
| **Chair** | Special Committee on Advanced-Major Access (26-department statistics, peer-school survey, final report) | 2026.08 – 2026.11 |
| **Member** | QUICK — Korea University Quantum Computing Society (HFSS/Q3D transmon & coupler team project) | 2026 – |
| **Auditor** | Division Executive Committee financial audit | 2026 H2 |
| **Student Ambassador** | 자음 — Division of Interdisciplinary Studies | 2025 – |

---

## Core Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Hardware & Physics** | Verilog HDL, FPGA (Spartan-7 / Vivado / Yosys), Ansys HFSS / Q3D, Python (`NumPy`, `SciPy`, `Qiskit`), learning Qiskit Metal & QICK |
| **Web & Cloud** | TypeScript, Next.js, FastAPI, Android (Kotlin) widgets, Vanilla PWA, Tailwind CSS, Firebase (Auth / Firestore RBAC), Vercel, GitHub Actions |
| **AI-Native Workflow** | Claude Code, Antigravity, Gemini / OpenAI / Anthropic APIs, Multimodal PDF & Audio Pipelines |
