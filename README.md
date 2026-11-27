
# PCPP for Bayesian Stochastic Block Models (BSSBM)

## Description

This repository contains the implementation and experimental analysis of PCPP for Bayesian Stochastic Block Models (BSSBM).

The project includes computational tools, simulation experiments, and applications for studying network structures, community detection, and Bayesian inference in stochastic block models.

## Repository Structure

```text
PCPP/
│
├── bdn_core/                   # Core implementation
├── bdn_test/                   # Testing components
├── build/                      # C++ build files
├── build_py/                   # Python build files
├── include/                    # C++ header files
│
├── python/
│   ├── blockdynamicnetworks/   # Python implementation
│   │
│   ├── experiment_colombian_politics/
│   │   ├── colombian_politics.py
│   │   ├── experiment_colombian_politics.ipynb
│   │   └── Results and visualizations
│   │
│   ├── experiments_6scenarios/
│   │   ├── experiment_6_scenarios.py
│   │   ├── experiment6scenarios.ipynb
│   │   └── Results and visualizations
│   │
│   ├── experiments_pcpp/
│   └── bindings.cpp
│
├── CMakeLists.txt
├── pyproject.toml
├── README.md
└── .gitignore
```

## Experiments

The repository includes two main experimental applications:

### 1. Colombian Politics

An empirical application involving Colombian political networks. It includes data processing, network construction, Bayesian inference, and visualization of inferred network structures.

### 2. Six Scenarios

A simulation study designed to compare model behavior under six different scenarios, including prior specifications and Bayesian stochastic block model configurations.

## Technologies

- **C++:** Core computational implementation.
- **Python:** Experimental analysis and data processing.
- **Jupyter Notebook:** Interactive experiments and visualization.
- **CMake:** C++ build configuration.