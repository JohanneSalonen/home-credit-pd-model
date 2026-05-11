# Retail Probability of Default (PD) Modeling: A LightGBM Meta-Learner Approach

## Objective
This repository contains a quantitative credit risk model predicting the Probability of Default (PD) for retail applicants. The project focuses on handling complex feature correlations, addressing "thin-file" applicant bias, and ensuring model robustness under simulated macroeconomic stress.

## Methodology

### 1. Data Architecture
* **Target Variable:** Binary default indicator (1 = Default, 0 = Non-Default).
* **Features:** Demographic, financial, and behavioral data.
* **Preprocessing:** [Insert brief note on imputation strategy, e.g., median imputation for income, WoE binning for categoricals].

### 2. Modeling Framework
* **Algorithm:** LightGBM. Chosen for its native handling of categorical features and efficiency with imbalanced tabular datasets.
* **Hyperparameter Tuning:** [Insert method, e.g., Bayesian Optimization via Optuna].

### 3. Model Validation & Interpretability
* **Performance Metrics:** Evaluated primarily on Gini coefficient ($Gini = 2 \times AUC - 1$), sliced across distinct applicant cohorts (Age, Income Quantiles) to identify residual heatmaps and structural biases.
* **Feature Effects:** Utilized Accumulated Local Effects (ALE) plots to isolate the unbiased main effects of highly correlated features (e.g., Age and Income), replacing standard Partial Dependence Plots (PDPs).
* **Stability Testing:** Conducted macroeconomic stress testing by simulating feature distribution shocks (e.g., 10% income reduction) and monitoring score divergence via the Population Stability Index (PSI).

## Repository Structure
* `notebooks/` - Exploratory Data Analysis (EDA) and ALE plot generation.
* `src/` - Core LightGBM training pipeline and PSI calculation scripts.
* `data/` - (Excluded via .gitignore)

## Results
* **Overall Gini:** [Insert Value]
* **Key Insight:** [Insert one sentence on what the ALE plot revealed about income/age dependencies].
