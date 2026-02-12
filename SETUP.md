# Setup (IBM Quantum + Jupyter + Qiskit)

## 1) IBM Quantum account

- Create an IBM Quantum account: https://quantum.cloud.ibm.com/
- Find your API token in the IBM Quantum platform (profile / API token)

## 2) Local environment

### Option A: Conda (recommended)
Create and activate an environment, then install:

- qiskit
- qiskit-ibm-runtime
- qiskit-machine-learning
- numpy, scipy, pandas, matplotlib
- scikit-learn
- jupyterlab

### Option B: pip
Install the same packages with pip in a venv.

## 3) First connectivity test

In a notebook:

- Import Qiskit
- Create a 1-qubit circuit (H then measure)
- Run on a simulator
- Configure your IBM Quantum credentials and run on a real backend (if available)
- Save results to a pandas DataFrame

## 4) Folder conventions

- Keep per-run logs in `experiments/logs/` as CSV
- Keep plots in `experiments/figures/`
- Keep short writeups in `experiments/reports/`

## 5) Recommended workflow habits

- Always record:
  - backend name
  - number of shots
  - transpiled depth + 2-qubit gate count
  - code version (git hash) if you use git
  - random seeds
  - timestamps
