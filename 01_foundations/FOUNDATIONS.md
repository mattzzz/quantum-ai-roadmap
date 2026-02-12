# 01 — Foundations (math, stats, physics refresher + first Qiskit circuits)

## Why this module exists
You already know linear algebra, ML, Python, and basic physics — but quantum computing requires **fast recall** of:
- complex vector spaces and inner products
- probability from amplitudes
- measurement as sampling
- tensor products and partial systems
- basic experimental statistics (shots, uncertainty)

---

## Learning objectives
By the end you can:
- explain and compute measurement probabilities from a statevector
- implement a minimal 1-qubit simulator
- build and run Bell states in Qiskit
- compute simple correlation statistics
- add uncertainty bars to experimental results

---

## Reading (core)
- Qiskit Textbook repo (browse chapters + demos): https://github.com/Qiskit/textbook
- IBM Quantum docs intro: https://quantum.cloud.ibm.com/docs
- IBM tutorials (Get started): https://quantum.cloud.ibm.com/docs/tutorials

**Optional reference**
- Nielsen & Chuang, *Quantum Computation and Quantum Information*, Ch. 1–2

---

## Videos (core)
- MIT OCW Quantum Physics I video lectures page: https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/video-lectures/
- MIT 8.04 YouTube playlist (Zwiebach): https://www.youtube.com/playlist?list=PLUl4u3cNGP61-9PEhRognw5vryrSEVLPr
- The Theoretical Minimum: Quantum Mechanics playlist: https://www.youtube.com/playlist?list=PL701CD168D02FF56F

---

## Stats & probability refresher (what you actually need)
### Distributions
- Bernoulli and binomial
- sample mean / variance
- confidence intervals for proportions (Wilson interval is good)
- bootstrapping for nontrivial metrics

### Metrics for comparing distributions
- Total Variation Distance (TVD)
- Hellinger distance
- KL divergence (be careful with zeros)

---

## Coding tasks (Jupyter)
Use: `notebooks/week01_foundations.ipynb` and `notebooks/week02_entanglement.ipynb`

1) **Minimal 1-qubit simulator**
- state as complex vector length 2
- gates as 2x2 unitaries
- measurement as sampling from |amplitude|^2

2) **Bloch intuition (optional)**
- visualize a few canonical states

3) **Bell state**
- build in Qiskit
- compute correlation between measurements

---

## Mini-project: Quantum State Lab
A notebook UI (simple) that:
- takes a gate list (e.g., ["H","Z","X"])
- outputs:
  - statevector
  - measurement histogram
  - a short “interpretation” text block (what the gates did)

---

## “What good looks like”
- your simulator matches Qiskit’s statevector for the same circuits
- you can predict histograms before running them
- your report includes uncertainty on measured probabilities
