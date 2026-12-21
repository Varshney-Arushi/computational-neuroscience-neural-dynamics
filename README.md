# Computational Neuroscience: Modelling Neural Dynamics

**Python | JupyterLab | NumPy | Matplotlib | Mathematical Modelling**

## Overview

This project explores neuronal dynamics through mathematical modelling and computational simulations using Python.

The aim was to investigate how neuronal activity evolves over time, how individual neurons interact within populations, and how connectivity influences the stability of neural networks.

The project progresses through five stages, moving from mathematical foundations to increasingly complex models of neural activity.

## Project Structure

```text
Project_2_Neural_Dynamics/
│
├── notebooks/
│   ├── 01_mathematical_foundations.ipynb
│   ├── 02_single_neuron_model.ipynb
│   ├── 03_dynamical_systems.ipynb
│   ├── 04_neural_population_model.ipynb
│   └── 05_network_dynamics.ipynb
│
├── data/
├── figures/
├── src/
├── report/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Notebooks

### 1. Mathematical Foundations
Introduces the mathematical concepts required for computational neuroscience, including:
- Differential equations and derivatives
- Euler's numerical integration method
- Vectors and matrices
- Eigenvalues and eigenvectors
- Equilibrium points and stability

### 2. Single-Neuron Modelling
Implements a Leaky Integrate-and-Fire (LIF) neuron model to investigate:
- Membrane potential dynamics
- Spike generation and threshold mechanisms
- Effects of changing input current
- Effects of changing firing thresholds
- Relationship between input current and firing rate

### 3. Dynamical Systems
Investigates the behaviour of dynamical systems through:
- Equilibrium points
- Stable and unstable behaviour
- Damped and undamped oscillations
- Phase-plane trajectories

### 4. Neural Population Modelling
Develops a simplified excitatory-inhibitory population model to investigate:
- Interactions between excitatory and inhibitory populations
- Equilibrium activity
- Effects of changing connection strengths
- Effects of external input
- Stability following changes in initial activity

### 5. Network Dynamics
Extends the modelling approach to a three-neuron interconnected network, investigating:
- Connectivity matrices
- Propagation of neuronal activity
- Effects of connection strength
- Eigenvalue analysis
- Stable and unstable network behaviour

## Key Findings

The simulations demonstrated several important principles:

- Increasing external input current increased neuronal firing rates in the LIF model.
- Damping caused oscillatory trajectories to converge towards equilibrium.
- Excitatory and inhibitory connections influenced population activity in opposing ways.
- Stronger recurrent connectivity could change a neural network from stable to unstable behaviour.
- Eigenvalue analysis provided a mathematical method for investigating network stability.

## Technologies Used

- **Python** – Model implementation and numerical simulations.
- **NumPy** – Numerical calculations, arrays and matrix operations.
- **Matplotlib** – Data visualisation and plotting.
- **JupyterLab** – Development and documentation of computational notebooks.

## Installation and Usage

1. Clone or download this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Launch JupyterLab:

```bash
python -m jupyterlab
```

4. Open the `notebooks` folder and run the notebooks in numerical order.

## Limitations and Future Development

The models provide simplified representations of neuronal behaviour. They do not fully capture biological complexity, including detailed ion-channel dynamics, synaptic plasticity, neuronal variability or large-scale network connectivity.

Future extensions could introduce nonlinear population models, larger neural networks, more complex connectivity structures and alternative numerical integration methods.

## Project Report

A full report detailing the mathematical methods, computational implementation, results, discussion and limitations is available in the `report` folder.

---

*Independent computational neuroscience project exploring mathematical modelling and neural dynamics.*