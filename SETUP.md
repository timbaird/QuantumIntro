# Setup

You only need a local Python environment for **Parts 1 & 2**. An **IBM Quantum account** is needed for **Part 3** only.

## 1. Python environment (all parts)

Requires Python 3.9+.

```bash
# from the repo root
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open the notebooks with Jupyter (`pip install jupyter` then `jupyter lab`) or VS Code.

**Verify it works:**

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator
qc = QuantumCircuit(1); qc.h(0); qc.measure_all()
print(AerSimulator().run(qc).result().get_counts())   # ~ {'0': 512, '1': 512}
```

## 2. IBM Quantum account (Part 3 only)

Students create this **at the start of Part 3** — not before (Parts 1–2 run entirely on the local simulator).

1. Sign up free at https://quantum.cloud.ibm.com (the **Open Plan** is free).
2. Copy your API token from the dashboard.
3. Save it once on your machine:

```python
from qiskit_ibm_runtime import QiskitRuntimeService
QiskitRuntimeService.save_account(channel="ibm_quantum_platform", token="PASTE_TOKEN", overwrite=True)
```

After that, `QiskitRuntimeService()` authenticates automatically.

### Open Plan limits (good to know)
- ~10 minutes of QPU time per rolling 28-day window — enough for several small jobs.
- **Jobs queue**, so wall-clock wait is unpredictable. Submit early and keep simulator results as a fallback.
- Open Plan runs in **job/batch mode only** (no sessions).

## No-install fallback
If local setup fights you, any hosted Jupyter that allows `pip install` works (the code is identical). Keep everything to the single IBM account to honour the "fewest accounts" goal.
