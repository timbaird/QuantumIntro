# Instructor Guide

Practical notes for running the QuantumIntro series. Students follow the notebooks; this is for you.

## Before each session
- Have students run the `SETUP.md` verification cell **the day before** — environment problems eat live time.
- Keep a working copy with all cells pre-run, so you can show expected output if a student is stuck.
- Each notebook is self-contained; nothing carries over in code, but concepts build, so run them in order.

## Timing (per part)
Detailed budgets are in each `Part-*/OVERVIEW.md`. Headlines:
- **Part 1** — setup 30m, L0 45m, L1 75m, L2 75m, buffer 15m.
- **Part 2** — recap 20m, L3 90m, L4 110m, buffer 20m.
- **Part 3** — account 30m, theory 45m, build+sim 75m, QPU submit+wait 45m, compare+wrap 45m.

## Fast-track: compressing 3 sessions into 2
For a sharper cohort:
- **Session 1** = Part 1 loops + Part 2's L3 (interference). Keep Bloch-sphere visualisation brief.
- **Session 2** = Part 2's L4 (Bernstein–Vazirani) + Part 3 (Grover capstone on hardware).
Pre-stage the IBM accounts before Session 2 so the queue wait doesn't compound setup time.

## The single biggest risk: QPU queue (Part 3)
- **Submit the hardware job early** — right after the simulator run — then teach into the wait.
- Open Plan jobs queue unpredictably; a job can take minutes to hours.
- Always keep the **simulator result** as the guaranteed deliverable. If hardware doesn't return in time, use the noisy-simulator cell (`AerSimulator.from_backend(backend)`) to demonstrate noise without the QPU.
- ~10 min QPU/28-day window is plenty for these tiny circuits; the constraint is wall-clock queue time, not compute budget.

## Common pitfalls & fixes
- **Bit-order confusion** — Qiskit prints `q1 q0` (qubit 0 on the right). Flag this early; it trips everyone in L2.
- **`plot_histogram`/`draw('mpl')` errors** — needs `matplotlib` and `pylatexenc`. Both are in `requirements.txt`.
- **Sampler needs measurements** — a circuit with no `measure` returns nothing useful. The notebooks include them; watch student edits.
- **"Probabilities didn't change with Z"** (L1) — this is *correct* and is the setup for interference in L3. Don't let students treat it as a bug.
- **Token/auth (Part 3)** — `save_account(...)` is run once; afterwards `QiskitRuntimeService()` just works. If auth fails, re-save with `overwrite=True`.
- **Backend transpilation** — hardware needs `generate_preset_pass_manager(backend=...)`; the raw circuit won't run as-is. The simulator is more forgiving (`transpile(qc, sim)`).

## Teaching beats worth emphasising
- L0: the 50/50 split *is* superposition — contrast with a deterministic X.
- L2: the **missing** `01`/`10` outcomes are the evidence of entanglement.
- L3: phase was invisible in L1; interference makes it decisive. This is the conceptual hinge of the whole course.
- L4: "one query vs n queries" — make the speedup concrete with a 20-bit secret.
- L5: the noise on the QPU isn't failure — it's the frontier (error mitigation/correction).

## Verification status
Notebook code was checked against current IBM/Qiskit documentation, and the quantum math (expected outputs) was verified numerically. A full live run-through in the target environment is the recommended final validation — best done in a real terminal (e.g. Claude Code) against actual IBM credentials.
