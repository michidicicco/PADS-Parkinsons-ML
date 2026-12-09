# Participant-Level Machine Learning Classification of Parkinson’s Disease Using Smartwatch Movement Data

Michelle Di Cicco  
Department of Biomedical Engineering, University of North Dakota  
CSCI 543 – Machine Learning, Fall 2026

[Final project report (PDF)](report/CS543%20Project%20Final%20Report.pdf) · [Evaluation notebook](notebooks/04_model_evaluation.ipynb) · [Results tables](outputs/tables/) · [Figures](outputs/figures/)

## Project Overview

This project uses supervised machine learning to distinguish participants with Parkinson’s disease (PD) from healthy controls using smartwatch accelerometer and gyroscope recordings. The evaluation focuses on generalization to unseen participants, with all recordings from a participant kept together to prevent subject-level data leakage.

## Dataset

The publicly available [Parkinson’s Disease Smartwatch (PADS) dataset](https://doi.org/10.13026/m0w9-zx22) contains 469 participants. The binary-classification cohort comprises 355 participants: 276 with PD and 79 healthy controls. Each participant contributed 22 individual wrist recordings across 11 standardized motor tasks, yielding 7,810 recordings.

The [processed feature dataset](data/pads_recording_features.csv) includes 7,810 recording-level observations, five metadata/label fields, and 96 numerical predictors. Raw recordings are not redistributed. See [dataset documentation](data/README.md) for attribution, access, and source-data organization.

Dataset publication: J. Varghese, A. Brenner, M. Fujarski, C. M. Van Alen, L. Plagwitz, and T. Warnecke, “Machine Learning in the Parkinson’s disease smartwatch (PADS) dataset,” *npj Parkinson’s Disease*, vol. 10, no. 1, p. 9, 2024. [DOI: 10.1038/s41531-023-00625-7](https://doi.org/10.1038/s41531-023-00625-7).

## Methodology

### Feature Engineering

Three-axis accelerometer and gyroscope signals were sampled at 100 Hz. A vector magnitude was calculated for each sensor, producing eight analyzed signals per recording.

Twelve features were extracted per signal: mean, standard deviation, median, minimum, maximum, range, root mean square (RMS), interquartile range (IQR), skewness, kurtosis, dominant frequency, and spectral energy. Frequency-domain features were calculated using a periodogram; the DC component was excluded when identifying dominant frequency. The resulting feature set contains 96 numerical predictors per recording. Demographics were excluded from model inputs.

### Models

- Logistic Regression: standardized features; maximum 5,000 iterations.
- Support Vector Machine: radial basis function kernel, C = 1.0, gamma = scale; standardized features.
- Random Forest: 500 decision trees; no feature scaling required.

Balanced class weights were applied to all three classifiers. Standardization was fitted within training partitions.

### Validation Strategy

Final evaluation uses five-fold stratified participant-grouped cross-validation with nested three-fold stratified group cross-validation for decision-threshold selection using Youden’s J statistic. Recording-level scores are averaged at the participant level before evaluation. Combined-task evaluation aggregates 22 recordings per participant; task-specific evaluation aggregates the two wrist recordings for each task.

The final report compares accuracy, balanced accuracy, sensitivity, specificity, F1 score, and ROC-AUC. Precision is also calculated in the notebooks and retained in the original result exports where applicable.

![Study workflow](outputs/figures/figure_1_workflow.png)

## Main Results

Values represent mean ± standard deviation across five outer validation folds.

| Model | Accuracy | Balanced Accuracy | Sensitivity | Specificity | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.789 ± 0.056 | 0.774 ± 0.032 | **0.794 ± 0.069** | 0.754 ± 0.038 | 0.851 ± 0.049 | 0.876 ± 0.029 |
| SVM | 0.775 ± 0.061 | **0.823 ± 0.022** | 0.740 ± 0.087 | **0.905 ± 0.056** | 0.834 ± 0.052 | **0.910 ± 0.024** |
| Random Forest | **0.800 ± 0.021** | 0.820 ± 0.022 | 0.786 ± 0.031 | 0.854 ± 0.042 | **0.858 ± 0.022** | **0.910 ± 0.020** |

Random Forest achieved the highest accuracy and F1 score, SVM achieved the highest balanced accuracy and specificity, and Logistic Regression achieved the highest sensitivity. SVM and Random Forest both achieved a mean ROC-AUC of 0.910. These descriptive comparisons do not establish statistical superiority.

### Motor-Task Analysis

The combined 11-task Random Forest model achieved balanced accuracy of 0.820 ± 0.022 and ROC-AUC of 0.910 ± 0.020. No individual task matched its performance. StretchHold achieved the highest individual-task balanced accuracy (0.741 ± 0.056).

![Task-specific Random Forest performance](outputs/figures/figure_2_task_performance.png)

### Feature Importance

Gyroscope Y dominant frequency was the highest-ranked individual predictor. Dominant frequency and IQR were the highest-ranked feature categories. Accelerometer and gyroscope features received nearly equal aggregate importance. Impurity-based feature importance describes model behavior and does not establish causality or clinical biomarker validity.

![Random Forest feature importance](outputs/figures/figure_3_feature_importance.png)

## Experimental Outputs

The original experimental result CSVs are archived in [outputs/tables/](outputs/tables/).

| File | Contents |
|---|---|
| [five_fold_model_results.csv](outputs/tables/five_fold_model_results.csv) | Outer-fold model performance and thresholds |
| [five_fold_model_summary.csv](outputs/tables/five_fold_model_summary.csv) | Mean and SD across folds |
| [task_specific_fold_results.csv](outputs/tables/task_specific_fold_results.csv) | Individual motor-task performance by fold |
| [task_specific_summary.csv](outputs/tables/task_specific_summary.csv) | Summary across all 11 motor tasks |
| [rf_feature_importance_categories.csv](outputs/tables/rf_feature_importance_categories.csv) | Individual predictor importance and categories |
| [rf_feature_type_importance.csv](outputs/tables/rf_feature_type_importance.csv) | Importance by feature category |
| [rf_sensor_importance.csv](outputs/tables/rf_sensor_importance.csv) | Importance by sensor modality |

## Repository Structure

```text
PADS-Parkinsons-ML/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   └── pads_recording_features.csv
├── notebooks/
│   ├── README.md
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_extraction.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_model_evaluation.ipynb
├── outputs/
│   ├── figures/
│   │   ├── figure_1_workflow.png
│   │   ├── figure_2_task_performance.png
│   │   └── figure_3_feature_importance.png
│   └── tables/
│       ├── five_fold_model_results.csv
│       ├── five_fold_model_summary.csv
│       ├── task_specific_fold_results.csv
│       ├── task_specific_summary.csv
│       ├── rf_feature_importance_categories.csv
│       ├── rf_feature_type_importance.csv
│       └── rf_sensor_importance.csv
└── report/
    ├── README.md
    └── CS543 Project Final Report.pdf
```

## Notebook Workflow

| Notebook | Purpose |
|---|---|
| [01 – Data Exploration](notebooks/01_data_exploration.ipynb) | Participant metadata, diagnostic distributions, motor tasks, and representative raw signals |
| [02 – Feature Extraction](notebooks/02_feature_extraction.ipynb) | Convert raw inertial recordings into the 96-feature dataset |
| [03 – Model Training](notebooks/03_model_training.ipynb) | Preliminary model development and comparison |
| [04 – Model Evaluation](notebooks/04_model_evaluation.ipynb) | Final nested participant-grouped evaluation, motor-task analysis, and feature importance |

## Reproducibility

### Verified computational environment

The model-training and final evaluation notebooks were successfully re-executed in separate temporary working directories using the original Anaconda Python environment on Windows 11. The Python version was **3.12.3** (conda-forge build). The package versions observed in that environment are pinned in [requirements.txt](requirements.txt).

| Core package | Version |
|---|---|
| Python | 3.12.3 |
| NumPy | 1.26.4 |
| pandas | 2.2.2 |
| SciPy | 1.13.1 |
| scikit-learn | 1.4.2 |
| Matplotlib | 3.10.8 |

The scikit-learn version is particularly important for reproducing the grouped cross-validation splits. Using a different version may change fold assignments and metrics despite fixed random seeds.

### Verification results

On December 8, 2026, all four local notebooks passed Python syntax validation after explanatory text cells were converted to Markdown. Notebooks 03 and 04 then completed execution in separate temporary directories using the processed feature dataset. All seven archived experimental CSVs matched the regenerated tables using `pandas.testing.assert_frame_equal` with `check_dtype=False`, `check_exact=False`, `rtol=1e-6`, and `atol=1e-8`.

| Archived table | Comparison |
|---|---|
| `five_fold_model_results.csv` | PASS |
| `five_fold_model_summary.csv` | PASS |
| `task_specific_fold_results.csv` | PASS |
| `task_specific_summary.csv` | PASS |
| `rf_feature_importance_categories.csv` | PASS |
| `rf_feature_type_importance.csv` | PASS |
| `rf_sensor_importance.csv` | PASS |

**7/7 tables matched within numerical tolerance.** Original experimental tables were preserved. This verification covers model training and evaluation from the processed features; notebooks 01 and 02 passed syntax validation but were not re-executed from the raw recordings during this check. The pinned versions document the observed environment; a fresh dependency installation and full execution of the packaged repository have not yet been tested.

### Installation

Download and extract this repository as a ZIP, or clone it using Git. In an environment with Python 3.12.3, run the following commands from the repository root:

```bash
python -m pip install -r requirements.txt
cd notebooks
python -m notebook
```

Select the kernel associated with that Python environment (check `sys.executable` and `sklearn.__version__` in a notebook). If using the original Anaconda installation, use its existing environment rather than upgrading its packages. For a new installation, using a dedicated environment is recommended.

### Quick reproduction

Run notebooks 03 and 04 in numerical order, restarting the kernel before running all cells in each notebook. No raw-data download is necessary because the model-ready CSV is included. Notebook 03 is preliminary; notebook 04 generates the final report results. Both notebooks prefer `outputs/tables/pads_recording_features.csv` when it exists and otherwise use `data/pads_recording_features.csv`.

### Full reproduction

Download PADS from [PhysioNet](https://doi.org/10.13026/m0w9-zx22) and extract it so that `data/PADS/patients/` and `data/PADS/movement/` exist relative to the repository root. Run notebooks 01 through 04 in numerical order from the notebooks directory. Notebook 02 writes `outputs/tables/pads_recording_features.csv`.

Result CSVs are saved under `outputs/tables/` and plots are displayed inline. Use a separate copy of the repository or back up the archived result tables before executing the notebooks, because execution may overwrite output CSVs.

## Limitations

The study addresses binary classification of Parkinson’s disease versus healthy controls, not differential diagnosis. External validation, demographic subgroup analysis, and further interpretability experiments are needed before drawing broader clinical conclusions.

## Course Project

Developed for CSCI 543 Machine Learning at the University of North Dakota. This repository is intended for educational and research purposes, not clinical diagnosis.
