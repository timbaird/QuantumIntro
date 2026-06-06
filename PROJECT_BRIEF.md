# QuantumIntro — Project Brief

A hand-held, hands-on intro to quantum computing for **moderately (not highly) technical students**. A spiral of theory → simulator exercise → more theory → harder exercise, culminating in a live-QPU capstone.

## Goal
- Each loop adds one concept and extends the *same* running codebase (grow one program, not disconnected snippets).
- End state: students have built something with real theoretical + implementation complexity, run on actual quantum hardware.

## Format
- **3 sessions**, each a 4-hour exercise (one per class). Author all 3.
- Include **fast-track notes** so a sharper group can compress to 2 sessions.

## Key decisions
- **Single provider: IBM end-to-end** — minimise student accounts. Only branch to other providers if IBM can't cover a need (it can).
  - Qiskit (SDK), Qiskit Aer (simulator) — no account needed.
  - IBM Quantum Composer (visual concept demos) — in-platform.
  - IBM Quantum Platform **Open Plan** — free QPU for the capstone (~10 min QPU/28-day window; 2026 promo can bump to 180 min/yr).
- **One account total**: IBM Quantum Platform, created only at Session 3 (Loops 0–4 run on Aer, no signup).
- **Quirk** (no-login browser circuit sim) allowed for visual interference demos where optimal; not required (Qiskit/Composer cover it).
- **Capstone: Grover's search** (2–3 qubits) — simulate, then run on IBM QPU, compare ideal vs noisy.

## The spiral (6 loops)
- **L0 Hello World** — qubit, superposition, measurement; H + measure, ~50/50 histogram.
- **L1 Single-qubit control** — Bloch sphere, X/Y/Z/H, rotations; prepare/rotate/measure (biased coin via Ry).
- **L2 Entanglement** — 2ⁿ state space, CNOT, Bell state, correlations.
- **L3 Interference & phase kickback** — relative phase as the advantage engine; H–Z–H, controlled-gate kickback.
- **L4 First algorithm** — oracles, query complexity; Bernstein–Vazirani (hidden bitstring in 1 query).
- **L5 Capstone: Grover** — amplitude amplification, oracle + diffusion; simulate → live QPU → noise comparison.

## Session packaging
- **S1** = L0–L2 (ends on entanglement).
- **S2** = L3–L4 (interference + Bernstein–Vazirani).
- **S3** = L5 (Grover capstone on live hardware).
- 2-session fast-track: S1 = L0–L3, S2 = L4–L5.

## Tech stack
- Python + Qiskit 2.x, `qiskit-aer`, `qiskit-ibm-runtime`.
- Primitives: **SamplerV2** (circuits must include measurements).
- Pattern: build circuit → `generate_preset_pass_manager(backend=...)` → `pm.run(qc)` → ISA circuit → `Sampler(mode=backend).run([isa])`.
- Open Plan: **job/batch mode only — no sessions**. Backend pick: `service.least_busy(operational=True, simulator=False)`.
- Local sim swap = same code, `backend = AerSimulator()` (incl. noisy sim).

## Repo layout (as built)
- `README.md` — series index + getting started.
- `SETUP.md` — Python env (all parts) + IBM account (Part 3 only).
- `requirements.txt` — qiskit, qiskit-aer, qiskit-ibm-runtime, matplotlib, pylatexenc.
- `Part-1/OVERVIEW.md` + `Part-1/part1_foundations_and_entanglement.ipynb` — L0–L2.
- `Part-2/OVERVIEW.md` + `Part-2/part2_interference_and_first_algorithm.ipynb` — L3–L4.
- `Part-3/OVERVIEW.md` + `Part-3/part3_capstone_grover_on_hardware.ipynb` — L5 (sim + live QPU).
- `instructor-guide.md` — timing, fast-track, pitfalls, teaching beats.
- `VALIDATION.md` — cell-by-cell work-through checklist (next action).
- Notebook generator scripts are NOT in the repo (they were scratch in Cowork). Edit the `.ipynb` files directly from here on.

## Notebook conventions (for future edits)
- Each notebook: markdown theory cell → code cell → *Your turn* exercise → solutions at bottom. Self-contained (no cross-notebook code deps); concepts build in order.
- Parts 1–2 simulator pattern: `sim = AerSimulator(); sim.run(transpile(qc, sim), shots=N).result().get_counts()`.
- Part 3 hardware pattern: `service.least_busy(operational=True, simulator=False)` → `generate_preset_pass_manager(backend=...)` → `SamplerV2(mode=backend).run([isa])` → `result[0].data.meas.get_counts()`. Open Plan = job/batch only, no sessions.
- Qiskit bit order is `q1 q0` (qubit 0 on the right) — relevant to all histogram readings.

## Transfer note
Repo files persist to local disk. Split: **authored curriculum in Cowork**; do **git + live-QPU validation in Claude Code / VS Code** against real IBM credentials. Same repo, no rework.

## Status
- [x] Free-tools survey done.
- [x] Curriculum design + decisions locked.
- [x] Current Qiskit/IBM Runtime API verified against IBM docs.
- [x] Quantum math verified numerically (50/50, 70/30, Bell, BV exact, Grover certainty).
- [x] Parts 1–3 notebooks + README + SETUP + instructor guide authored.
- [ ] **NEXT: end-to-end execution validation** (run every cell in a real Qiskit env; see `VALIDATION.md`). Not yet run — Cowork sandbox blocks the Qiskit install.
- [ ] Part 3 live-QPU path untested against real credentials (highest-risk item).
