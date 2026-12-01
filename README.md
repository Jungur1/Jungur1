# Jun Hyuk Won (원준혁)

**Electrical Engineering Track @ Korea University** (Division of Interdisciplinary Studies)  
Building across **Quantum Hardware & FPGA/Verilog** and **AI-Native Production Web Apps**.

---

## Featured Projects

### 1. Duet — Student Council Handover Portal
- **Live**: https://duet-handover.vercel.app *(repository kept private for internal council data)*
- **Stack**: Vercel, Firebase Auth (Custom Token), Cloud Firestore RBAC, JavaScript, Automated E2E & Security Checks
- **Role**: Solo end-to-end build — product planning, frontend UI, Firestore role-based access control (`firestore.rules`), security/E2E verification scripts, and production deployment in collaboration with AI coding agents.

### 2. Superconducting Qubit Coupler (CSDTC) Electromagnetic Redesign
- **Context**: Korea University Quantum Society (`QUICK`) — Transmon Pad & Junction Modeling
- **Stack**: Ansys HFSS (Eigenmode / 5-port BBQ / EPR), Q3D, Python (`SciPy`, `NumPy`)
- **Highlights**:
  - Reproduced the capacitive-shunted double-transmon coupler (Li et al., arXiv:2503.03053) 2Q+coupler cell.
  - Diagnosed a 3.5x static-vs-full-wave `ZZ` crosstalk degradation caused by ground-return coupling (`C12 < 0`).
  - Engineered a fabricable CPW + airbridge + TSV redesign achieving **5-port BBQ `-39.6 kHz` / EPR `-38.7 kHz`** (0.9 kHz agreement), dressed modes within **0.15%** of paper targets, and **100% `|ZZ| ≤ 50 kHz`** across a ±5% parameter sweep.

### 3. AI-Native Hackathon Starter Kit & Digital Hardware Labs
- **Live Starter**: https://ku-hashed-hackathon-2026.vercel.app
- **Stack**: Next.js 16 (App Router), TypeScript, Tailwind CSS, Vercel Analytics, Zod, Verilog / FPGA
- **Highlights**:
  - Built a zero-login, 10-second try-it-now web starter with one-click presets, shareable links, Vercel Analytics, and a built-in feedback pipeline for rapid build-publish-validate loops.
  - Designed and simulated sequential digital logic and FSM modules in Verilog/FPGA (Digital Systems Lab).

---

## Core Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Hardware & Simulation** | Verilog, FPGA, Ansys HFSS / Q3D, Python (`NumPy`, `SciPy`, `QuTiP`, `scqubits`) |
| **Web & Cloud** | TypeScript, Next.js, Tailwind CSS, Firebase (Auth / Firestore RBAC), Vercel |
| **AI-Native Workflow** | Claude Code, Antigravity, Gemini / OpenAI / Anthropic APIs |
