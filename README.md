# Gen Z Mental Wellness Multivariate Monitoring

## Overview

This project analyses the Gen Z Mental Wellness dataset from a multivariate perspective, combining exploratory, predictive and classification-oriented methods. The work studies how lifestyle habits, digital exposure and psychological wellbeing variables relate to anxiety and burnout risk in a young population.

## Dataset/Source

The analysis is based on the Gen Z Mental Wellness dataset. After preprocessing and sample selection, the final working sample contains 2,064 observations.

The raw Excel file is not included in this standalone repository. The study is organized into two analytical blocks: lifestyle and digital habits for `Anxiety_Score`, and psychological wellbeing variables for `Burnout_Risk`.

## Methodology

- PCA for latent structure exploration.
- Hotelling T2 and SPE diagnostics for multivariate monitoring.
- MLR, PCR and PLS to model `Anxiety_Score`.
- PLS-DA for burnout risk discrimination.
- Random Forest as a nonlinear predictive benchmark.
- Cross-validation for model selection.
- Confusion matrices, ROC curves and classification metrics for assessment.

## Main Outputs

- Notebook-based analysis in `notebooks/`.
- Final coursework report in `report/`.
- Multivariate interpretation, diagnostic plots and model comparison.

## Tools

Python, Dragonet, PCA, PLS, PCR, PLS-DA, Random Forest, Hotelling T2, SPE diagnostics, cross-validation and data visualization.

## Repository Structure

```text
.
|-- data/
|   `-- README.md
|-- notebooks/
|   `-- gen_z_mental_wellness_multivariate_monitoring.ipynb
|-- report/
|   `-- gen_z_mental_wellness_multivariate_monitoring.pdf
|-- results/
|   `-- figures/
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Data Availability Note

The raw Excel dataset is intentionally excluded. Keep it local unless publication permission is confirmed.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/gen_z_mental_wellness_multivariate_monitoring.ipynb
```

Place the local dataset in `data/` before running the notebook.
