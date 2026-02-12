# 02 — Circuits & Hardware Reality (transpilation, primitives, noise, experiments)

## Learning objectives
By the end you can:
- transpile for specific backends and interpret what changed
- explain coupling maps and why 2‑qubit gates are expensive
- execute with IBM primitives workflow (Sampler/Estimator where appropriate)
- design experiments with repeated trials and uncertainty reporting

---

## Reading (core)
- IBM tutorials index: https://quantum.cloud.ibm.com/docs/tutorials
- IBM “Get started with primitives”: https://quantum.cloud.ibm.com/docs/guides/get-started-with-primitives
- IBM “Introduction to primitives”: https://quantum.cloud.ibm.com/docs/guides/primitives
- IBM “Primitives examples”: https://quantum.cloud.ibm.com/docs/guides/primitives-examples

---

## Videos (suggested)
- IBM Quantum YouTube channel (hardware + runtime talks): https://www.youtube.com/@IBMQuantum
- Look for: “transpilation”, “noise”, “runtime primitives”, “hardware calibration”

---

## Coding tasks
Use: `notebooks/week03_transpilation.ipynb` and `notebooks/week04_noise_stats.ipynb`

1) **Transpilation study**
- build 3 circuits: shallow, medium, deep
- transpile for 2–3 backends
- record:
  - depth
  - 2-qubit gate count
  - layout mapping (where possible)

2) **Execution study**
- run each circuit on:
  - simulator
  - noisy simulator (if available)
  - hardware (if quota/time allows)
- save all run metadata into a DataFrame

3) **Stats layer**
- add confidence intervals on measured probabilities
- compute divergence vs ideal

---

## Mini-project: Backend benchmarking dashboard
A single notebook that:
- sweeps circuit depth
- runs (sim/hardware)
- plots divergence vs depth
- includes uncertainty bands
- outputs a short summary table

---

## “What good looks like”
- you can explain why the transpiled circuit changed
- you can predict which backend will perform better for your circuit family
- you log metadata reliably (backend, shots, time, depth, 2q count)
