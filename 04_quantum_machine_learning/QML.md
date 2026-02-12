# 04 — Quantum Machine Learning (kernels + QNNs + evaluation discipline)

## Learning objectives
By the end you can:
- build and evaluate a quantum kernel method
- build a small variational classifier (QNN)
- compare to classical baselines honestly
- quantify stability across seeds/shots
- decide when QML is a reasonable tool vs a demo

---

## Reading (core)
- Qiskit Machine Learning tutorials: https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html
- IBM QML course intro (optional): https://qiskit.qotlabs.org/learning/courses/quantum-machine-learning/introduction

**Optional but recommended**
- Qiskit Textbook: variational quantum regression demo:
  - https://github.com/Qiskit/textbook/blob/main/notebooks/ch-demos/variational-quantum-regression.ipynb

---

## Videos (suggested)
- IBM Quantum channel: https://www.youtube.com/@IBMQuantum
- Search terms: “quantum kernels”, “variational classifier”, “shot noise training”, “hybrid optimization”

---

## Datasets (simple, standard)
- Iris (toy, fast)
- Breast cancer (better signal)
- Optional: make a small custom dataset from your interests

---

## Notebooks
- `notebooks/week09_quantum_kernels.ipynb`
- `notebooks/week10_qnn_classifier.ipynb`

---

## Mini-projects
### Kernel bake-off
Compare 2–3 feature maps on:
- accuracy (CV)
- runtime
- stability across seeds
- sensitivity to shots

### Noise-aware training report
- compare simulator vs noisy simulator vs limited hardware runs
- identify failure modes:
  - barren plateaus / flat gradients
  - optimizer instability
  - too few shots → noisy gradients

---

## “What good looks like”
- you never claim “quantum advantage” from a small demo
- you report baselines and uncertainty
- you keep runs reproducible (seeds, configs, logged metadata)
