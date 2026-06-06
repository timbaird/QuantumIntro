# Part 1 — Foundations & Entanglement

**Session 1 of 3 · ~4 hours · Loops 0–2 · Simulator only (no account needed)**

## Goal
Get from zero to building and measuring an **entangled pair**. Students leave able to write, run, and read the output of a multi-qubit circuit on the Aer simulator.

## Concepts covered
- What a qubit is; superposition; measurement as probabilistic collapse.
- The circuit model; gates as reversible unitaries.
- Bloch sphere; X / Y / Z / H and rotation gates.
- Why state space grows as 2ⁿ; tensor products.
- CNOT, entanglement, and correlated measurement.

## The loops
- **L0 — Hello Quantum World.** One qubit, apply H, run 1024 shots, read the ~50/50 histogram.
- **L1 — Single-qubit control.** Prepare/rotate/measure specific states; visualise on the Bloch sphere; build a *biased* quantum coin with Ry(θ).
- **L2 — Entanglement.** Build a Bell state with H + CNOT; measure correlations; show they hold across bases.

## Tools
- Qiskit + Qiskit Aer, run locally (or in any hosted notebook). **No IBM account required this session.**
- Optional: Quirk (no-login browser) for live visual intuition.

## Outcomes — by the end students can
- Construct a circuit, add gates and measurements, run it on a simulator.
- Interpret a counts histogram and connect it to superposition.
- Explain and demonstrate entanglement with a Bell state.

## Time budget (guide)
- Setup + environment check: ~30 min
- L0 theory + exercise: ~45 min
- L1 theory + exercise: ~75 min
- L2 theory + exercise: ~75 min
- Buffer / recap: ~15 min

## Fast-track note (2-session variant)
If compressing to 2 sessions, this Part absorbs **L3 (interference)** as well — keep L1 lean and move briskly through Bloch-sphere visualisation.

## Prerequisites
Basic Python (functions, lists, running a notebook cell). No prior quantum or linear-algebra background assumed; matrices introduced only as needed.
