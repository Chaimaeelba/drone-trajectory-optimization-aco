# Ant Colony Optimization for Feature Selection and Drone Routing

## Overview
This project explores **Ant Colony Optimization (ACO)** and hybrid metaheuristic approaches for solving two combinatorial optimization problems:

- Feature selection for machine learning classification
- Drone trajectory optimization (Traveling Salesman Problem variant)

The goal is to evaluate how ACO-based methods perform in terms of:
- Solution quality
- Convergence behavior
- Stability across iterations
- Computational efficiency

---

## Problem Motivation

Many real-world problems involve large combinatorial search spaces where exhaustive search is not feasible.

This project investigates bio-inspired optimization techniques as efficient alternatives for:
- Selecting the most relevant features in predictive modeling
- Optimizing travel routes for autonomous drone delivery systems

---

## 1. Feature Selection using ACO

We evaluate multiple ACO-based and hybrid strategies on the Breast Cancer dataset.

### Methods Compared
- Standard ACO
- Valadi 2021 (ACO + Gini importance + correlation heuristic)
- Khushaba 2008 (ACO + Differential Evolution)
- Proposed hybrid method (ACO + DE + Gini + correlation)

### Methodology
- Fitness function: cross-validation accuracy (Random Forest)
- Data preprocessing: standardization (StandardScaler)
- Heuristics:
  - Feature importance (Gini index)
  - Feature correlation penalty
- Binary ACO formulation (feature selection vs rejection)
- Differential Evolution used for population refinement in hybrid modes

### Outputs
- Best feature subset per method
- Classification accuracy comparison
- Number of selected features
- Convergence curves across iterations

---

## 2. Drone Trajectory Optimization (ACO-TSP)

A second module applies classical ACO to a drone routing problem modeled as a Traveling Salesman Problem.

### Setup
- Randomly generated delivery points in a 2D space
- Baseline method: Nearest Neighbor heuristic
- Optimization method: Ant Colony Optimization

### ACO Mechanism
- Pheromone-based probabilistic path construction
- Heuristic information based on inverse distance
- Iterative pheromone update with evaporation

### Outputs
- Optimized drone route
- Total travel distance comparison:
  - Greedy baseline vs ACO solution
- Visual representation of routes

---

## Key Features

- Hybrid ACO + Differential Evolution framework
- Feature selection with real ML evaluation
- Stability and convergence analysis
- Drone routing optimization using ACO-TSP
- Fully reproducible experiments (fixed random seed)
- Visual analytics (plots and convergence curves)

---

## Results Summary

### Feature Selection
- Hybrid ACO variants outperform standard ACO
- Correlation-aware heuristics improve stability
- DE improves exploration and convergence behavior

### Drone Routing
- ACO consistently outperforms greedy nearest-neighbor
- Produces shorter and more optimized trajectories

---

## Tech Stack

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Random Forest
- Metaheuristics (ACO, Differential Evolution)

---

## Reproducibility

All experiments are reproducible using:
- Fixed random seed (np.random.seed(42))
- Controlled evaluation pipeline
- Cross-validation for model scoring

---

## Outputs

The project generates:
- Feature selection comparison plots
- Convergence curves per method
- Drone trajectory visualization

Example outputs:
- `comparison_plot.png`
- `comparaison_itineraires_drones.png`

---

## Conclusion

This project demonstrates how Ant Colony Optimization can be extended into hybrid frameworks to solve:

- High-dimensional feature selection problems
- Route optimization problems in drone systems

It highlights the importance of:
- Hybrid metaheuristics
- Stability-aware evaluation
- Multi-strategy benchmarking
