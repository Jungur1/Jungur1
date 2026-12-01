# Jun Hyuk Won (원준혁)

**Electrical Engineering Track @ Korea University** (Division of Interdisciplinary Studies)  
Building across **Quantum Hardware & FPGA/Verilog** and **AI-Native Production Web Apps**.

- **Portfolio (Live)**: https://jungur1.github.io/jungur1-portfolio/
- **Instant Live Demo (120m Study Ledger PWA)**: https://jungur1.github.io/jungur1-portfolio/demos/study-ledger/
- **HFSS Superconducting Qubit Report (PDF)**: https://jungur1.github.io/jungur1-portfolio/assets/docs/CSDTC_HFSS_Report_2026.pdf

---

## Featured Systems

### 1. Duet — Student Council Handover Portal
- **Live**: https://duet-handover.vercel.app *(repository kept private for internal council data)*
- **Stack**: Vercel, Firebase Auth (Custom Token), Cloud Firestore RBAC, JavaScript, Automated E2E & Security Checks
- **Role**: Solo end-to-end build in collaboration with AI coding agents — product planning, frontend UI, Firestore role-based access control (`firestore.rules`), security/E2E verification gates, and production deployment.

### 2. Study Hub — Dual-Engine AI Desktop Study App
- **Repo**: https://github.com/Jungur1/study-hub
- **Stack**: Python, Claude Code CLI (`claude -p`), Gemini API, `KUrowser` LMS Sync, WebView UI
- **Highlights**:
  - Integrates with [`KUrowser`](https://github.com/leetae9yu/KUrowser) to sync university LMS materials without duplication (`sync_state.json`).
  - Runs a dual-engine AI pipeline (Claude Code + Gemini) that reads PDF figures/equations and generates 3-tier exam notes (core summary, Python-verified practice problems, 1-page cheat sheet).
  - Unifies earlier standalone pipelines (`exam_prep`, `lecture_ai`, syllabus auto-classifier) into one daily desktop workflow.

### 3. Superconducting Qubit Coupler (CSDTC) Electromagnetic Redesign
- **Context**: Korea University Quantum Society (`QUICK`) — Transmon Pad & Junction Modeling
- **Stack**: Ansys HFSS (Eigenmode / 5-port BBQ / EPR), Q3D, Python (`SciPy`, `NumPy`)
- **Highlights**:
  - Reproduced the capacitive-shunted double-transmon coupler (Li et al., arXiv:2503.03053) 2Q+coupler cell and diagnosed a 3.5x static-vs-full-wave `ZZ` crosstalk degradation caused by ground-return coupling (`C12 < 0`).
  - Engineered a fabricable CPW + airbridge + TSV redesign achieving **5-port BBQ `-39.6 kHz` / EPR `-38.7 kHz`** (0.9 kHz agreement), dressed modes within **0.15%**, **100% `|ZZ| ≤ 50 kHz`** across a ±5% sweep, and **−17.1 dB** return-current reduction.

### 4. 4-bit Simple Computer & FPGA Peripherals
- **Context**: Digital Systems Lab (KECE)
- **Stack**: Verilog HDL, Xilinx Vivado, FPGA Board
- **Highlights**:
  - Designed a modular 4-bit CPU (Control Unit, Datapath, Register File, Memory) in Verilog HDL, verified via simulation testbenches, and drove keypad, 7-segment, and LCD peripherals on physical FPGA hardware.

---

## Rapid AI & Web Prototypes

| Project | Summary | Links |
| :--- | :--- | :--- |
| **120m Study Ledger (PWA)** | Swiss Editorial offline-first focus timer & daily study ledger (zero-dependency PWA) | [Live Demo](https://jungur1.github.io/jungur1-portfolio/demos/study-ledger/) · [Repo](https://github.com/Jungur1/study-ledger-pwa) |
| **AI-Native Hackathon Starter Kit** | 10-second try-it-now Next.js 16 starter with presets, Vercel Analytics & feedback widget | [Live Starter](https://ku-hashed-hackathon-2026.vercel.app) |
| **KakaoTalk Morning Weather Bot** | Serverless 07:30 KST weather & fine-dust briefing via GitHub Actions + Kakao REST API | [Repo](https://github.com/Jungur1/kakao-weather-bot) |
| **Personal Portfolio Site** | Swiss Editorial portfolio showcasing live demos, HFSS figures & architecture diagrams | [Live Site](https://jungur1.github.io/jungur1-portfolio/) · [Repo](https://github.com/Jungur1/jungur1-portfolio) |

---

## Core Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Hardware & Physics** | Verilog HDL, FPGA (Vivado), Ansys HFSS / Q3D, Python (`NumPy`, `SciPy`, `Qiskit`) |
| **Web & Cloud** | TypeScript, Next.js, Vanilla PWA, Tailwind CSS, Firebase (Auth / Firestore RBAC), Vercel, GitHub Actions |
| **AI-Native Workflow** | Claude Code, Antigravity, Gemini / OpenAI / Anthropic APIs, Multimodal PDF & Audio Pipelines |
