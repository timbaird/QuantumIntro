# QuantumIntro

A hand-held, hands-on introduction to quantum computing for **moderately technical students**. A spiral of short theory → simulator exercise → more theory → harder exercise, across three ~4-hour sessions, culminating in running a real algorithm on a **live IBM quantum computer**.

## The series

| Part | Folder | Focus | Account? |
|------|--------|-------|----------|
| **1 — Foundations & Entanglement** | `Part-1/` | Superposition, single-qubit control, Bell states | None |
| **2 — Interference & a First Algorithm** | `Part-2/` | Interference, phase kickback, Bernstein–Vazirani | None |
| **3 — Capstone: Grover on Real Hardware** | `Part-3/` | Grover's search, simulator → live QPU, noise | IBM (free) |

Each folder has an `OVERVIEW.md` (goal, timing, outcomes) and a teaching notebook with theory, runnable code, exercises, and solutions.

## Getting started

1. Read `SETUP.md` and install dependencies (`requirements.txt`).
2. Work through the notebooks in order: `Part-1` → `Part-2` → `Part-3`.
3. Parts 1–2 run entirely on the local simulator — **no account needed**. Create the free IBM account only at Part 3.

## Design principle

Everything stays on **one provider (IBM)** to minimise student accounts: Qiskit (SDK) + Qiskit Aer (simulator) for Parts 1–2, IBM Quantum Platform Open Plan (free QPU) for the Part 3 capstone. The only external tool is the optional, no-login **Quirk** browser visualiser.

See `PROJECT_BRIEF.md` for the full design rationale and `instructor-guide.md` for running the sessions.
