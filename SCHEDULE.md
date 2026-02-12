# 16‑Week Schedule (10–15 hours/week)

This is a structured plan with **weekly goals**, **reading + videos**, **coding tasks**, and **mini‑projects**.  
If you have extra time, do the “Stretch” items.

> Time budget suggestion:  
> **(1)** 2–3h reading/videos, **(2)** 5–8h coding, **(3)** 2–4h mini-project + writeup.

---

## Week 0 — Setup & sanity checks (3–6h)

**Goals**
- IBM Quantum account ready
- Jupyter environment ready
- First circuits run on simulator + (optionally) hardware

**Do**
- Follow `SETUP.md`
- Read: IBM docs intro + tutorials  
  - https://quantum.cloud.ibm.com/docs  
  - https://quantum.cloud.ibm.com/docs/tutorials

**Mini**
- “Hardware vs simulator sanity check”  
  Run a small circuit family (depth sweep) and compare distributions.

Deliverable: `experiments/reports/week00_sanity_check.md`

---

## Week 1 — Linear algebra refresher for QC + probability basics

**Read / watch**
- MIT OCW 8.04 video lectures (basic concepts): https://ocw.mit.edu/courses/8-04-quantum-physics-i-spring-2016/pages/video-lectures/
- MIT 8.04 (YouTube playlist option): https://www.youtube.com/playlist?list=PLUl4u3cNGP61-9PEhRognw5vryrSEVLPr
- Qiskit Textbook “Basics” sections: https://github.com/Qiskit/textbook

**Focus**
- Complex vectors, inner products, norm
- Unitaries, eigenvalues/eigenvectors intuition
- Probability refresher: Bernoulli, binomial, expectation, variance

**Code**
- Notebook `notebooks/week01_foundations.ipynb`:
  - implement a tiny 1‑qubit statevector simulator (just enough)
  - confirm normalization, inner product, unitary preservation
  - simulate measurement as sampling from |amplitudes|^2

**Mini-project**
- “Quantum State Lab” v0: choose a gate sequence → show state + measurement histogram.

Deliverable: `experiments/reports/week01_state_lab_v0.md`

---

## Week 2 — Qubits, Bloch sphere intuition, tensor products

**Watch**
- Susskind/Theoretical Minimum QM playlist: https://www.youtube.com/playlist?list=PL701CD168D02FF56F
- Stanford Susskind QM lectures (playlist): https://www.youtube.com/playlist?list=PLYzrP90d3HwcyIkwkfUrtZF9_JuC2trGa

**Read**
- Qiskit Textbook: single-qubit gates, measurement, multi-qubit systems
- Optional: Nielsen & Chuang Ch. 1–2 (classic reference)

**Code**
- Build Bell state in Qiskit
- Compute correlation statistics
- Implement tensor product helpers in numpy

**Mini-project**
- “Entanglement notebook”: show why Bell correlations aren’t explainable by independent qubits.

Deliverable: `experiments/reports/week02_entanglement.md`

---

## Week 3 — Circuits, transpilation, coupling maps, backend reality

**Read**
- IBM tutorials: https://quantum.cloud.ibm.com/docs/tutorials
- IBM “Get started with primitives”: https://quantum.cloud.ibm.com/docs/guides/get-started-with-primitives
- IBM “Introduction to primitives”: https://quantum.cloud.ibm.com/docs/guides/primitives

**Code**
- Build 3 circuits of increasing depth
- Transpile for 2–3 backends; compare depth + 2q gate count
- Execute and store results (DataFrame)

**Mini-project**
- “Backend benchmarking dashboard” v1 (single notebook):
  - depth sweep
  - plot divergence vs depth

Deliverable: `experiments/reports/week03_backend_benchmark.md`

---

## Week 4 — Noise, calibration awareness, statistics for experiments

**Stats you need**
- Shot noise and binomial confidence intervals
- Repeated trials, bootstrapping
- Divergence metrics (TVD / KL / Hellinger) and when to use them

**Read**
- Qiskit Textbook hardware notebooks (e.g., randomized benchmarking, quantum volume):
  - https://github.com/Qiskit/textbook/blob/main/notebooks/quantum-hardware/randomized-benchmarking.ipynb
  - https://github.com/Qiskit/textbook/blob/main/notebooks/quantum-hardware/measuring-quantum-volume.ipynb

**Code**
- Add confidence intervals to your depth-sweep plots
- Repeat same circuit multiple times; quantify run-to-run variability

**Mini-project**
- “Noise report”: a short writeup on what changed and why.

Deliverable: `experiments/reports/week04_noise_stats.md`

---

## Week 5 — Grover / amplitude amplification (toy but foundational)

**Read**
- Qiskit Textbook Grover section (or algorithm chapter)
- Optional: short lecture on interference intuition

**Code**
- Implement an oracle for a small search space
- Plot success vs iteration count
- Run on simulator + try hardware with tiny sizes

**Mini-project**
- “Grover under noise”: show where noise breaks the quadratic intuition.

Deliverable: `experiments/reports/week05_grover_noise.md`

---

## Week 6 — Phase estimation (why periodicity matters)

**Read**
- Qiskit Textbook phase estimation / Shor chapter for context:
  - https://github.com/Qiskit/textbook/blob/main/notebooks/ch-algorithms/shor.ipynb

**Code**
- Build a small unitary with known eigenphase
- Do iterative demos; evaluate output distribution

**Mini**
- “Phase estimation demo pack”: 2–3 examples with different phases.

Deliverable: `experiments/reports/week06_phase_estimation.md`

---

## Week 7 — VQE (chemistry / physics flavored optimization)

**Read**
- Qiskit Textbook VQE molecules notebook:
  - https://github.com/Qiskit/textbook/blob/main/notebooks/ch-applications/vqe-molecules.ipynb

**Code**
- VQE on a 2-qubit Hamiltonian
- Log optimizer trajectory as a training curve

**Mini-project**
- “VQE as ML”: treat parameters like a model, energy like loss, plot learning curves.

Deliverable: `experiments/reports/week07_vqe.md`

---

## Week 8 — QAOA for MaxCut + classical baselines

**Read**
- Qiskit Textbook QAOA / optimization materials (where available)

**Code**
- Generate graphs (small random + one “real-ish” graph)
- Implement classical baselines (greedy, simulated annealing, or ILP for small n)
- Compare with QAOA (small depth)

**Mini-project**
- “Optimization study”: performance vs depth vs noise (simulated noise model ok).

Deliverable: `experiments/reports/week08_qaoa_maxcut.md`

---

## Week 9 — QML Part 1: Quantum kernels (most stable entry)

**Read**
- Qiskit Machine Learning tutorials index:
  - https://qiskit-community.github.io/qiskit-machine-learning/tutorials/index.html
- Optional: IBM “Quantum machine learning” course page:
  - https://qiskit.qotlabs.org/learning/courses/quantum-machine-learning/introduction

**Code**
- Dataset: Breast cancer or Iris
- Baseline: classical SVM (RBF + linear)
- Quantum kernel SVM with 2–3 feature maps
- Cross-validation, confusion matrix, runtime notes

**Mini-project**
- “Kernel bake-off”: accuracy + stability + compute cost.

Deliverable: `experiments/reports/week09_qkernel_bakeoff.md`

---

## Week 10 — QML Part 2: Variational classifier (QNN) + training stability

**Focus**
- shot noise as gradient noise
- seeds and reproducibility

**Code**
- Implement a variational classifier
- Track training curves over multiple seeds
- Compare simulator vs noisy simulator vs limited real hardware runs

**Mini-project**
- “Noise-aware training”: what fails first and how you detect it.

Deliverable: `experiments/reports/week10_qnn_training.md`

---

## Week 11 — Error mitigation basics + evaluation discipline

**Read**
- IBM primitives examples:
  - https://quantum.cloud.ibm.com/docs/guides/primitives-examples

**Code**
- Pick one earlier experiment and add mitigation where available
- Report results with uncertainty

**Mini**
- “Before/after mitigation”: show what improved and what didn’t.

Deliverable: `experiments/reports/week11_error_mitigation.md`

---

## Week 12 — Reproducible research notebook + lightweight “paper format”

**Goal**
- Produce an exportable notebook + report with:
  - dataset description
  - method
  - hyperparameters / circuit details
  - results with uncertainty
  - limitations

**Mini-project**
- “Repro pack”: a polished notebook + report.

Deliverable: `experiments/reports/week12_repro_pack.md`

---

## Week 13 — Interpretations of QM: what changes, what doesn’t

**Rule**
- The circuit math stays the same; interpretations change the story.

**Read (books)**
- Sean Carroll — *Something Deeply Hidden*
- Carlo Rovelli — *Helgoland*
- David Deutsch — *The Fabric of Reality* (broad, ambitious)

**Watch**
- Sean Carroll talks on many-worlds (YouTube)
- Sabine Hossenfelder videos on interpretations (YouTube)

**Code**
- “Wigner’s friend (toy)” circuit model:
  - system register + “observer” register entanglement
  - compare predictions under explicit assumptions

Deliverable: `experiments/reports/week13_interpretations.md`

---

## Week 14 — Consciousness & multiverse: a disciplined exploration

**Goal**
- Learn the landscape without over-claiming.

**Mini-project**
- “Claim classifier”: collect 30 claims from articles/videos and label:
  - testable / falsifiable
  - interpretive but consistent
  - speculative
  - category error / misuse of terms

Deliverable: `experiments/reports/week14_claim_classifier.md`

---

## Week 15 — Industry landscape: paradigms + approaches + roadmaps

**Goal**
- Understand who is building what, and what “progress” means in each paradigm.

Use `07_industry_landscape/INDUSTRY.md` as your template.

Deliverable: `experiments/reports/week15_industry_map.md`

---

## Week 16 — Capstone build + presentation

Pick one capstone (see `CAPSTONE.md`) and deliver:
- one notebook
- one short report
- one slide deck (optional)

Deliverable: `experiments/reports/week16_capstone.md`
