# AE4350 — Bio-Inspired Design: An Evolutionary Approach to Adaptive Cruise Control

Lynn Esmee van der Hammen — AE4350, Bio-Inspired Intelligence and Learning for Aerospace Applications, TU Delft (2025-2026, Q4/Q5)

## Overview

This project investigates whether an evolutionary algorithm can learn to reconstruct human longitudinal driving behaviour on a highway, using the NGSIM vehicle trajectory dataset, without any explicit distance or range-rate sensor input. A data-cleaning and feature-engineering pipeline (Kalman-filtered kinematics, a human perception-reaction-time delay, and a Social Value Orientation behavioural proxy) feeds two independently implemented evolutionary controllers:

- **NEAT** (NeuroEvolution of Augmenting Topologies) — a recurrent neural controller evolved with [`neat-python`](https://github.com/CodeReclaimers/neat-python).
- **A custom hybrid evolutionary algorithm (EA)** — a piecewise-linear controller genome with a threshold-based split between "close" and "far" driving regimes, evolved from scratch in this notebook.

Both are benchmarked across multiple feature sets and five fitness functions (MSE, MAE, a complexity penalty, a deadzone formulation, and a human-inspired asymmetric variant), using a fixed 15-vehicle multi-vehicle hold-out set. The best model found is a hyperparameter-tuned NEAT controller (`delayed_deadzone_mse_dz0.05_asym1.25_w30`), reaching a multi-vehicle RMSE of 0.314 ± 0.106, ahead of the refined hybrid EA (0.379 ± 0.167) and both trivial baselines — though paired Wilcoxon signed-rank tests show these improvements are a consistent trend rather than a statistically confirmed effect at this sample size.

Full methodology, results, and discussion are in the accompanying technical report.

## Repository contents

```
├── Bio_Inspired_Design.ipynb   # Main notebook: full pipeline, both controllers, all experiments
├── report.tex / report.pdf     # Technical report (LaTeX source + compiled PDF)
├── refs.bib                    # Bibliography
├── figs/                       # Figures used in the report appendix
└── README.md
```

## Pipeline structure (notebook)

1. **Data cleaning & sanity checks** — download/cache the NGSIM I-80 trajectory data, verify the 10 Hz sampling rate, remove acceleration-clipping artefacts, deduplicate and construct per-vehicle tracks (minimum 100 valid frames).
2. **Feature engineering** — derive lead-vehicle velocity from headway, apply a 2D Kalman filter to smooth ego/lead velocity and acceleration, construct a 1.5 s perception-reaction-time delay, estimate a Social Value Orientation (SVO) proxy per track, and select features via Random Forest importance.
3. **Baselines** — mean-acceleration and zero-acceleration baselines, evaluated on the same fixed 15-vehicle hold-out set used everywhere else.
4. **NEAT** — fitness function design (stratified sampling, variance-preservation penalty, five fitness variants), an initial feature/fitness sweep, a confirmatory perception-reaction-delay sweep, and a targeted 63-configuration hyperparameter refinement.
5. **Custom hybrid EA** — a 5×4 feature-set/fitness-function sensitivity sweep, followed by elite model refinement (multi-seed training, rate-of-change smoothing).
6. **Final comparison** — head-to-head multi-vehicle RMSE comparison and paired Wilcoxon signed-rank significance testing between NEAT, the hybrid EA, and both baselines.

## Requirements

```
pip install neat-python pandas numpy requests scikit-learn matplotlib seaborn scipy tqdm
```

The notebook was developed and run in Google Colab (with an optional T4 GPU, though the evolutionary algorithms here run on CPU).

## How to run

1. Open `Bio_Inspired_Design.ipynb` in Jupyter or Google Colab.
2. Run the environment setup cell to install dependencies.
3. Run all cells sequentially from top to bottom — later cells (feature engineering, NEAT sweeps, hybrid EA sweeps) depend on dataframes and configuration objects (`df_final`, `df_model_delayed`, `FEATURE_SETS`, `eval_vehicle_sample`, etc.) created earlier in the notebook.
4. Full re-training of all NEAT and hybrid EA sweeps (Sections 8–10 of the notebook) is computationally the most expensive part; saved model checkpoints are written to `experiment_results/` as each sweep completes, so later analysis/plotting cells can be re-run independently without re-training.

## Report

The full technical report (`report.pdf`), including method details, all sweep results, sensitivity analyses, and the final significance testing, is included in this repository and was submitted as the deliverable for the AE4350 individual assignment.
