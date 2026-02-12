# 05 — Error Mitigation + Statistics + Reproducibility

## Learning objectives
By the end you can:
- apply basic readout error mitigation where available
- evaluate results with uncertainty
- run repeated trials and bootstrap metrics
- produce a clean “paper-like” result section from a notebook

---

## Reading (core)
- IBM primitives examples: https://quantum.cloud.ibm.com/docs/guides/primitives-examples
- Qiskit Textbook hardware notebooks:
  - Randomized benchmarking: https://github.com/Qiskit/textbook/blob/main/notebooks/quantum-hardware/randomized-benchmarking.ipynb
  - Quantum volume: https://github.com/Qiskit/textbook/blob/main/notebooks/quantum-hardware/measuring-quantum-volume.ipynb

---

## Notebooks
- `notebooks/week11_error_mitigation.ipynb`
- `notebooks/week12_reproducibility.ipynb`

---

## What to add to your experiment discipline
- Always report:
  - number of shots
  - number of repeats
  - backend name + date/time
  - transpiled depth and 2‑qubit gate count
- For plots:
  - include confidence intervals or variability bands
- For comparisons:
  - use metrics that handle sample noise

---

## Mini-project: Repro pack
Pick one earlier study (QAOA or QML kernel) and produce:
- a cleaned notebook with narrative
- a short report with tables/plots
- a “limitations” section that is specific
