# Part 2 — Interference & a First Algorithm

**Session 2 of 3 · ~4 hours · Loops 3–4 · Simulator only (no account needed)**

## Goal
Reveal *why* quantum computers can win: **interference**. Then use it to run a real algorithm that beats the classical approach — recovering a hidden bitstring in a single query.

## Concepts covered
- Relative phase; interference as the actual source of quantum advantage.
- Phase kickback (a controlled gate imprinting phase on the control).
- Oracles and query complexity (classical vs quantum query counts).

## The loops
- **L3 — Interference & phase kickback.** Show H–Z–H deterministically flips an outcome (interference made visible); implement phase kickback with a controlled gate.
- **L4 — Bernstein–Vazirani.** Build an oracle hiding a secret bitstring; recover the whole string in **one** quantum query vs n classical queries.

## Tools
- Qiskit + Qiskit Aer, run locally. **Still no IBM account required.**
- Optional: Quirk for visualising interference and phase live.

## Outcomes — by the end students can
- Explain interference and demonstrate it changing a measurement outcome.
- Describe and use phase kickback.
- Implement an oracle and run Bernstein–Vazirani, articulating the speedup.

## Time budget (guide)
- Recap of Part 1: ~20 min
- L3 theory + exercise: ~90 min
- L4 theory + exercise: ~110 min
- Buffer / recap + capstone teaser: ~20 min

## Fast-track note (2-session variant)
In the 2-session variant this Part = **L4 + L5 (Grover capstone)**; L3 moves into Part 1. Plan for the live-QPU run here instead of a third session.

## Prerequisites
Part 1 (superposition, single-qubit gates, entanglement). Builds directly on the same codebase.
