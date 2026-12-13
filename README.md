# Paris Bike Traffic Forecasting
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistics-00798C)
![Academic Project](https://img.shields.io/badge/Project-Academic-172A45)
[![Notebook Validation](https://github.com/helya1/paris-bike-traffic-forecasting/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/helya1/paris-bike-traffic-forecasting/actions/workflows/notebook-check.yml)

**24-hour bicycle traffic forecasting using MLP and 1D CNN architectures**

Master 2 in Statistics — University of Strasbourg, December 2026  
Author: Helya Amiri

## Overview

This academic project investigates how neural networks can forecast hourly bicycle traffic across Paris. For each counter and day, the objective is to predict the next 24 hourly counts using historical traffic, calendar features and optional weather information.

The study covers 2023–2025: approximately 3.87 million raw records, 130 retained counters, and 1,023,964 observed test hours across 118 counters in 2025.

## Methodology

- Data quality analysis: multiple counting channels, renamed counters, sensor outages, outliers and potentially non-random missing observations.
- Causal preprocessing of historical traffic, observation masks and training-only scaling.
- Temporal split: training (Jan 29, 2023–Sep 30, 2024), validation (Oct–Dec 2024), and held-out test (2025).
- Comparison of a weekly seasonal naive baseline, MLP, 1D CNN, and an MLP+ control with a comparable parameter count.
- Four history lengths (1, 7, 14 and 28 days), with and without observed target-day weather, and three random seeds per main configuration.
- Masked MAE training objective, WAPE-based validation and evaluation, block bootstrap, ablation studies, and weather sensitivity experiments.

## Main results

Test performance in 2025 (lower WAPE is better). Individual-model results are mean ± sample standard deviation over three seeds; ensembles average predictions before evaluation.

| Model | History | Weather | WAPE (%) |
| --- | --- | --- | ---: |
| Weekly naive baseline (J−7, with fallback) | 7 days | No | 25.78 |
| MLP | 7 days | No | 17.20 ± 0.08 |
| CNN 1D | 7 days | No | 17.34 ± 0.14 |
| MLP | 14 days | Observed | 14.68 ± 0.07 |
| CNN 1D | 7 days | Observed | 14.93 ± 0.28 |
| Ensemble of 3 MLPs | 14 days | Observed | 14.24 |
| Ensemble of 3 CNNs | 7 days | Observed | 14.43 |
| Mixed ensemble (3 MLPs + 3 CNNs) | 14 / 7 days | Observed | 14.12 |

For a midnight forecast without target-day weather, the selected 7-day MLP reduces WAPE by 33.3% relative to the weekly naive baseline. The mixed ensemble achieves the lowest observed WAPE (45.2% relative reduction), but it is exploratory and uses observed target-day weather. The MLP has a lower mean WAPE in all eight matched main configurations. Six of eight individual 95% block-bootstrap intervals favor the MLP; two are inconclusive. These individual intervals are not adjusted for multiple comparisons and are conditional on the trained models; they compare averaged predictions, not mean individual WAPEs.

![WAPE by history length and model](figures/wape_by_history.png)

### Traffic profiles

![Hourly profiles and daily traffic evolution, fixed panel of 91 counters](figures/traffic_profiles.png)

### Example of hourly predictions

![One week of hourly forecasts at boulevard Mortier](figures/weekly_forecast.png)

## Weather and limitations

The main weather experiments use actual observed weather for the target day, not archived forecasts available at midnight. These results represent a favorable information scenario, not verified operational performance. Daily aggregates recover about 64% of the gain from hourly weather in the seven-day-history comparison. Simulated weather errors suggest sensitivity to rainfall timing; these perturbations are not calibrated against real weather forecasts.

Other limitations include a single held-out test year, a short seasonal validation window, tuning with one seed, and suspected censoring of high counts in 2025. Comparisons against reference SARIMAX results supplied in the course assignment are indicative because their evaluation masks are unknown.

## Repository contents

- `paris_bike_traffic_forecasting.ipynb` — final report and appendices in French, with code and saved outputs (109 cells).
- [`presentation/presentation.pdf`](presentation/presentation.pdf) — 20-minute defense slides (18 main slides and 8 backup slides).
- `figures/` — selected plots from the notebook.
- `data/README.md` — input data requirements and provenance.
- `requirements.txt` — Python dependencies.

## Reproduction

Use Python 3 and a virtual environment. From the repository root:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell with `.venv\Scripts\Activate.ps1`, or on macOS/Linux with `source .venv/bin/activate`.

```bash
python -m pip install -r requirements.txt
jupyter notebook paris_bike_traffic_forecasting.ipynb
```

Place the two course input files in `data/` as described in [data/README.md](data/README.md). Weather files are downloaded automatically if absent. Run the notebook from the first cell to the last. A CUDA GPU is recommended for the full training grid; the code falls back to CPU. Training outputs are cached in `results/`, which is not included in this repository. The recorded training environment includes a Tesla T4, PyTorch 2.14.1+cu130 and pandas 2.2.3. The dependency list is a starting point, not a fully locked or independently tested environment. Weather data files may be revised upstream; exact numerical reproduction requires the original snapshots and matching software/hardware.

## Validation and AI assistance

The GitHub Actions workflow checks notebook structure, Python syntax and recorded execution errors; it does not rerun training. The final report was revised without rerunning the full training grid. ChatGPT and Claude were used for code review, consistency checks and writing assistance, as described in Appendix A.3 of the notebook.
