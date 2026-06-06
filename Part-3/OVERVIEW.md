# Part 3 — Capstone: Grover's Search on Real Hardware

**Session 3 of 3 · ~4 hours · Loop 5 · IBM Quantum account required**

## Goal
Build a genuine quantum algorithm — **Grover's search** — run it on the simulator, then on a **live IBM QPU**, and compare ideal vs noisy results. This is the payoff the whole series builds toward.

## Concepts covered
- Amplitude amplification; the oracle + diffusion operator.
- The geometric picture (rotating the state toward the marked item).
- Real-hardware reality: noise, error, and why results aren't perfect.

## The loop
- **L5 — Grover's search.** Mark a target item with an oracle, amplify it with the diffusion operator over 2–3 qubits, measure the marked item with high probability. Run on Aer → run on IBM QPU → compare histograms and discuss noise.

## Tools
- Qiskit + `qiskit-ibm-runtime` (SamplerV2).
- **IBM Quantum Platform — Open Plan (free).** Students create the account at the start of this session.
- Open Plan = job/batch mode only; pick backend via `service.least_busy(operational=True, simulator=False)`.

## Account & runtime notes
- Free Open Plan: ~10 min QPU time per rolling 28-day window — plenty for a few small Grover jobs, but **jobs queue**, so wall-clock time is unpredictable. Build in a wait/buffer and have the simulator results ready as fallback.
- Same code runs on simulator and hardware — only the backend line changes.

## Outcomes — by the end students can
- Explain and implement Grover (oracle + diffusion).
- Submit a job to real quantum hardware and retrieve results.
- Compare ideal vs noisy output and reason about error.

## Time budget (guide)
- IBM account setup + auth: ~30 min
- L5 theory: ~45 min
- Build + simulate Grover: ~75 min
- Submit to QPU + wait/queue: ~45 min (queue-dependent)
- Compare results + series wrap-up / next steps: ~45 min

## Risk & contingency
Queue delays are the main risk. Mitigations: submit the QPU job early (right after simulating), continue discussion while it queues, and keep simulator output as a guaranteed result if hardware is unavailable.

## Prerequisites
Parts 1–2 (entanglement, interference, phase kickback, oracles). Grover combines all of them.
