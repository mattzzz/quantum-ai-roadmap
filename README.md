# Quantum Computing + AI + Physics + Philosophy Roadmap (IBM/Qiskit)

This repository is a **16‑week, notebook-driven roadmap** for learning quantum computing using **IBM Quantum + Qiskit** with a practical thread through **AI/ML**, plus a **carefully separated** physics/philosophy exploration (interpretations, multiverse, consciousness claims).

You said you’ve studied **linear algebra, ML, Python, and basic physics**, but want a refresher + any stats/prob you’ll need — this plan includes that.

---

## How to use this repo

- Follow the week-by-week plan in **SCHEDULE.md**
- Each module has its own guide in `01_foundations/`, `02_circuits_hardware/`, etc.
- Do the coding in `notebooks/` (stubs included) and keep your results in `experiments/`
- Every module ends in a **mini‑project** and “what good looks like” checks.

---

## Tooling

- Python 3.10+ recommended
- JupyterLab / Jupyter Notebook
- Qiskit (core), plus optional:
  - qiskit-ibm-runtime (for IBM Quantum access)
  - qiskit-machine-learning
  - scikit-learn, numpy, scipy, pandas, matplotlib

### Suggested environment (conda)
Create an environment and install packages:
- qiskit
- qiskit-ibm-runtime
- qiskit-machine-learning
- numpy scipy pandas matplotlib scikit-learn jupyter

(Exact commands are in `SETUP.md`.)

---

## Learning outcomes

By the end you will be able to:

- Build, transpile, and execute circuits on IBM simulators + real QPUs
- Understand **noise**, calibration reality, transpilation, and backend constraints
- Implement and evaluate:
  - Grover/amplitude amplification demos
  - Phase estimation demos
  - VQE and QAOA on toy problems
- Build **hybrid QML** pipelines (kernels + QNNs) with honest evaluation
- Do basic **error mitigation** and write reproducible experiment notebooks
- Understand major industry approaches and how IBM fits among them
- Explore interpretations/multiverse/consciousness **without conflating** them with established physics

---

## Quick links (official + durable)

- IBM Quantum Platform: https://quantum.cloud.ibm.com/
- IBM Quantum Tutorials: https://quantum.cloud.ibm.com/docs/tutorials
- IBM docs “Get started with primitives”: https://quantum.cloud.ibm.com/docs/guides/get-started-with-primitives
- Qiskit Textbook (GitHub): https://github.com/Qiskit/textbook
- Qiskit Machine Learning tutorials: https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html

---

## Repo map

- `SCHEDULE.md` — the full 16‑week plan
- `SETUP.md` — environment + IBM account setup
- `01_foundations/` — math/physics/stats refresher + first circuits
- `02_circuits_hardware/` — transpilation, coupling maps, hardware reality
- `03_algorithms/` — Grover, phase estimation, VQE, QAOA
- `04_quantum_machine_learning/` — kernels, QNNs, hybrid training, evaluation
- `05_error_mitigation/` — mitigation + statistics + reproducibility
- `06_physics_philosophy/` — interpretations, multiverse, consciousness (carefully)
- `07_industry_landscape/` — players, paradigms, roadmaps
- `notebooks/` — week-by-week notebook stubs
- `experiments/` — where you store results, CSV logs, plots, short reports

---

## Suggested capstones

1) **Reproducible QML on hardware**  
2) **QAOA vs classical optimization under noise**  
3) **Interpretations demo pack (circuits + commentary + epistemic labeling)**

Start with the schedule.
