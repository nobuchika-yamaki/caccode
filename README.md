README (Reviewer Code)

This repository contains all code required to reproduce the results reported in the manuscript.

Overview
The code simulates a minimal redundant control system with stochastic perturbations and computes all metrics used in the paper, including task error, coordination index (CAC), null-space ratio, recovery time, and Δerror distributions. It also generates all figures (Figures 1–5) and summary statistics.

Requirements
Python 3.x
numpy
pandas
matplotlib

Installation
Install dependencies using:
pip install numpy pandas matplotlib

Execution
Run the main script from the terminal:
python main_analysis.py

Outputs
All outputs are automatically saved to the Desktop in a folder named:
results_variability_study/

This folder includes:

* CSV files (summary statistics, trial-level data)
* Figures (PNG format, corresponding to Figures 1–5)
* Log file (execution progress and parameters)

Reproducibility
All simulations use fixed random seeds to ensure reproducibility. Each condition is simulated with multiple trials as described in the Methods section.

Notes for Reviewers
The code is self-contained and requires no external data. Default parameters reproduce all results reported in the manuscript. Key parameters (noise level, control gain) can be modified in the configuration section of the script.

Contact
For questions regarding the code or reproduction of results, please contact the corresponding author.
