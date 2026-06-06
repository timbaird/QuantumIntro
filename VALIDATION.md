# Validation Checklist

End-to-end execution work-through. **Status: not yet run.** Do this in a real Qiskit environment (Claude Code in VS Code is the plan). The Cowork sandbox couldn't install Qiskit, so all code below is verified against IBM docs + numerically, but never executed in Qiskit.

## Context for a future Claude session
- Goal of this repo: 3-session hands-on quantum intro for moderately-technical students. See `PROJECT_BRIEF.md` for full design and decisions.
- Your job in this pass: run every notebook cell top-to-bottom, confirm outputs match the expectations noted in the notebooks, fix anything that breaks, commit fixes.
- Most likely to need fixes: **Part 3 hardware path** (live API + credentials). Parts 1–2 are simulator-only and lower risk.

## 0. Environment
- [ ] `python -m venv .venv && source .venv/bin/activate` (Win: `.venv\Scripts\activate`)
- [ ] `pip install -r requirements.txt`
- [ ] Confirm Qiskit version is 2.x and `qiskit-ibm-runtime` is recent. If APIs differ from the notebooks, the patterns to check are `SamplerV2`, `generate_preset_pass_manager`, `service.least_busy`, and `result[0].data.meas.get_counts()`.
- [ ] `jupyter lab` (or open notebooks in VS Code).

## 1. Part 1 — `part1_foundations_and_entanglement.ipynb`
- [ ] Setup-check cell prints versions + a ~50/50 counts dict.
- [ ] L0: H circuit draws; histogram ~50/50; X-exercise gives 100% `1`.
- [ ] L1: Bloch sphere renders; Ry biased coin reads ~`P(0)=0.70`; adding `Z` does **not** change probabilities (this is intended).
- [ ] L2: Bell state draws; histogram ~50% `00` / ~50% `11`, near-zero `01`/`10`; GHZ shows only `000`/`111`.
- [ ] Solutions cell runs clean.
- [ ] Visuals render (needs `matplotlib` + `pylatexenc`).

## 2. Part 2 — `part2_interference_and_first_algorithm.ipynb`
- [ ] L3: H-Z-H gives ~100% `1`; H-H gives ~100% `0`; phase-kickback statevector prints.
- [ ] L4: `bernstein_vazirani('101')` recovers `101` as the dominant outcome; longer secret (`110101`) also recovered.
- [ ] Solutions cell runs clean.

## 3. Part 3 — `part3_capstone_grover_on_hardware.ipynb` (HIGHEST RISK)
- [ ] `save_account(...)` with a real token succeeds; `QiskitRuntimeService()` then authenticates.
- [ ] Simulator Grover gives ~100% `11`; the mark-`10` exercise gives ~100% `10`.
- [ ] `service.least_busy(operational=True, simulator=False)` returns a backend name.
- [ ] `generate_preset_pass_manager` transpiles `grover` without error.
- [ ] `SamplerV2(mode=backend).run([isa_grover])` submits; `job.job_id()` prints.
- [ ] After the queue clears, `result[0].data.meas.get_counts()` returns counts (confirm the `.data.meas` register name — measure_all uses `meas`; verify it didn't get renamed by transpilation).
- [ ] Comparison `plot_histogram([counts, hw_counts], legend=[...])` renders.
- [ ] Noisy-sim cell (`AerSimulator.from_backend(backend)`) works as the no-QPU fallback.

## Known watch-items
- **Register name**: hardware result access assumes the classical register is `meas` (from `measure_all()`). If a custom register or transpilation changes this, adjust `result[0].data.<name>.get_counts()`.
- **Open Plan queue**: jobs can take minutes–hours. Submit early; keep simulator/noisy-sim results as guaranteed output.
- **`channel='ibm_quantum_platform'`**: confirm this is still the correct channel string at validation time (IBM has changed channel naming before).
- **Bit order**: Qiskit prints `q1 q0`.

## On completion
- [ ] Update `PROJECT_BRIEF.md` Status: mark validation done, note any fixes.
- [ ] Commit.
