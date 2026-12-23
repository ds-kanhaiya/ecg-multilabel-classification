
# ECG Multilabel Classification

## Overview
A machine learning research project for multilabel ECG arrhythmia classification using the Chapman–Shaoxing ECG Arrhythmia Dataset.

Each ECG record can have multiple associated diagnosis labels.

## Dataset
- Dataset: Chapman–Shaoxing ECG Arrhythmia Dataset
- Sampling frequency: 500 Hz
- Duration: 10 seconds
- Leads: 12
- Diagnosis labels: 94

## Project Pipeline
1. Raw data inspection and header repair
2. Signal quality assessment
3. Diagnosis mapping and multilabel preparation
4. ECG preprocessing and feature engineering
5. Iterative multilabel stratified splitting
6. Machine learning model development
7. Threshold optimisation
8. Model evaluation and comparison

## Models
- Random Forest
- XGBoost
- Gradient Boosting
- K-Nearest Neighbours

## Technology Stack
Python, NumPy, Pandas, SciPy, Scikit-learn, WFDB, XGBoost and Google Colab.

## Repository Structure
- `notebooks/` — Experimental notebooks
- `src/` — Reusable Python modules
- `configs/` — Project configuration
- `tests/` — Validation tests
- `reports/` — Research reports
- `models/` — Model artefacts

## Data Policy
Raw ECG data and large processed datasets are stored separately in Google Drive and are not committed to GitHub.

## Reproducibility
Random seed: 42

Data splitting: Iterative multilabel stratification (70/15/15).
