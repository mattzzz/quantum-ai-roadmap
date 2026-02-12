# 03 — Core Algorithms (Grover, phase estimation, VQE, QAOA)

## Learning objectives
By the end you can:
- implement and explain amplitude amplification intuition
- implement a basic phase estimation demo (small unitary)
- run VQE for a tiny Hamiltonian and interpret convergence
- run QAOA for MaxCut and compare to classical baselines

---

## Reading (core)
- Qiskit Textbook demos and algorithm chapters: https://github.com/Qiskit/textbook
- Shor chapter (for phase estimation context): https://github.com/Qiskit/textbook/blob/main/notebooks/ch-algorithms/shor.ipynb
- VQE molecules demo: https://github.com/Qiskit/textbook/blob/main/notebooks/ch-applications/vqe-molecules.ipynb

---

## Videos (suggested)
- Look for “Grover explained”, “phase estimation”, “VQE”, “QAOA” on:
  - IBM Quantum channel: https://www.youtube.com/@IBMQuantum
  - University lecture clips (MIT/Stanford)

---

## Notebooks
- `notebooks/week05_grover.ipynb`
- `notebooks/week06_phase_estimation.ipynb`
- `notebooks/week07_vqe.ipynb`
- `notebooks/week08_qaoa.ipynb`

---

## Mini-projects
### A) Grover under noise
- demonstrate success probability vs iteration on sim
- show degradation on noisy/hardware runs

### B) Phase estimation demo pack
- 2–3 unitaries with known phases
- interpret distributions and failure modes

### C) VQE as “ML training”
- treat energy as loss
- plot energy vs iteration for different optimizers/seeds

### D) QAOA vs classical
- small graph family
- compare to greedy and exact (for small n)
- report tradeoffs: depth, shots, runtime, stability

---

## “What good looks like”
- you can articulate which parts are quantum subroutines vs classical outer loops
- you can debug when results go off (depth too high, too few shots, optimizer instability)
