
# Mathematics & Science Foundations for This Course

This document is a structured checklist of **all mathematics, physics, statistics, and computational concepts** needed to comfortably complete the Quantum + AI roadmap.

It is organized into:

1. Linear Algebra
2. Probability & Statistics
3. Classical Mechanics & Waves (minimal physics refresher)
4. Quantum Mechanics Foundations
5. Optimization & Machine Learning Math
6. Information Theory
7. Numerical & Scientific Computing Skills

You do NOT need mastery of everything — but you should be comfortable with most of it.

---

# 1. Linear Algebra (Core Language of Quantum Computing)

## Vectors & Spaces
- Complex vector spaces
- Basis and change of basis
- Linear independence
- Span
- Dimension
- Orthonormal bases

## Inner Products
- Complex inner product
- Norm induced by inner product
- Orthogonality
- Projection

## Matrices
- Matrix multiplication
- Hermitian conjugate (dagger)
- Unitary matrices
- Hermitian matrices
- Trace
- Determinant (basic understanding)

## Eigen Concepts
- Eigenvalues and eigenvectors
- Diagonalization
- Spectral theorem (for Hermitian matrices)
- Matrix exponentials (basic intuition)

## Tensor Products
- Kronecker product
- Multi-qubit state construction
- Partial systems intuition

### Must Be Fluent With:
- 2x2 and 4x4 complex matrices
- Basic linear transformations in ℂ²

---

# 2. Probability & Statistics (For Experiments & QML)

## Probability
- Random variables
- Bernoulli and binomial distributions
- Expectation
- Variance
- Law of large numbers (intuition)

## Sampling
- Monte Carlo sampling
- Shot noise in experiments
- Sampling error scaling ~ 1/sqrt(N)

## Confidence Intervals
- Binomial confidence intervals
- Bootstrap resampling
- Basic hypothesis testing

## Comparing Distributions
- Total variation distance
- KL divergence (and its caveats)
- Hellinger distance

## ML Evaluation
- Train/test split
- Cross-validation
- Confusion matrix
- Bias vs variance

---

# 3. Classical Physics Refresher (Minimal)

You do NOT need advanced classical mechanics.

Understand:
- Waves and interference
- Complex exponentials as oscillations
- Basic harmonic motion
- Linear systems intuition

Optional but helpful:
- Lagrangians (just conceptual awareness)

---

# 4. Quantum Mechanics Foundations

## Postulates of Quantum Mechanics
1. States are vectors in Hilbert space
2. Observables are Hermitian operators
3. Measurement gives eigenvalues
4. Evolution is unitary

## Core Concepts
- Superposition
- Measurement collapse (operational rule)
- Born rule (probability = |amplitude|²)
- Entanglement
- Density matrices (basic awareness)
- Decoherence (conceptual)

## Important Mathematical Objects
- Pauli matrices
- Hadamard gate
- Rotation gates
- Controlled operations

## Interpretation Awareness
- Copenhagen
- Many-worlds
- QBism
- Decoherence

(You do not need to "believe" any interpretation — just understand what changes and what does not.)

---

# 5. Optimization & ML Mathematics

## Gradients
- Partial derivatives
- Chain rule
- Gradient descent intuition

## Optimization
- Convex vs non-convex landscapes
- Local minima
- Learning rate
- Stochastic gradients

## Loss Functions
- Mean squared error
- Cross-entropy

## Kernel Methods
- Feature maps
- Gram matrix
- SVM intuition

---

# 6. Information Theory (Lightweight but Useful)

## Entropy
- Shannon entropy
- Cross entropy
- KL divergence

## Mutual Information
- Conceptual understanding

## Quantum Information (Basic Awareness)
- Von Neumann entropy
- Density matrix formalism

---

# 7. Numerical & Scientific Computing

## Python Skills
- NumPy (matrix ops)
- SciPy basics
- Pandas for logging
- Matplotlib for plotting

## Numerical Stability
- Floating-point awareness
- Sampling variance
- Sensitivity to initialization

## Reproducibility
- Random seeds
- Logging metadata
- Experiment tracking discipline

---

# If You Want To Be Extremely Strong

Study:
- Functional analysis basics
- Lie groups (SU(2) intuition)
- Advanced statistics
- Quantum error correction theory

---

# Minimum Competency Checklist

If you can:
- Multiply complex matrices comfortably
- Explain why unitary matrices preserve norms
- Compute binomial confidence intervals
- Understand eigenvectors of Pauli matrices
- Implement gradient descent from scratch

You are fully ready for this course.

---

# Final Advice

Quantum computing is:
- 40% linear algebra
- 30% probability/statistics
- 20% physics
- 10% software engineering discipline

Master the algebra + statistics and everything else becomes much easier.
