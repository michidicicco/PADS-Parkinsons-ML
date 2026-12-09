# Notebooks

Run the analysis notebooks in the following order:

1. `01_data_exploration.ipynb` — explore participant metadata, condition distributions, task structure, and representative raw accelerometer/gyroscope signals.
2. `02_feature_extraction.ipynb` — convert raw smartwatch recordings into 96 statistical and frequency-domain features per recording.
3. `03_model_training.ipynb` — develop Logistic Regression, Support Vector Machine, and Random Forest models while preserving participant identity during train/test splitting.
4. `04_model_evaluation.ipynb` — perform the final 5-fold participant-grouped evaluation with nested threshold selection, task-specific analysis, and Random Forest feature-importance analysis.

The raw PADS dataset is expected locally under `data/PADS/` and is not committed to this repository.

## Reproducing the analysis

Use Python 3.12.3 with the pinned dependencies in requirements.txt, particularly scikit-learn 1.4.2, to reproduce the reported results. Install dependencies from the repository root with `python -m pip install -r requirements.txt`, then launch Jupyter from `notebooks/`. Run notebooks 03 and 04 directly using the included `data/pads_recording_features.csv`, or download raw PADS as described in [the data README](../data/README.md) and run notebooks 01–04 in order. Notebook 02 writes a regenerated CSV to `outputs/tables/`; notebooks 03 and 04 prefer that copy when available. Notebook 04 generates the final report results; notebook 03 is preliminary. Output tables are saved to `outputs/tables/` and plots are displayed inline. Execute the notebooks in a separate repository copy to avoid overwriting the archived experimental results.

## Verified Computational Environment

- Python 3.12.3
- NumPy 1.26.4
- pandas 2.2.2
- SciPy 1.13.1
- scikit-learn 1.4.2
- Matplotlib 3.10.8

Exact package versions are provided in
[requirements.txt](../requirements.txt).

All four notebooks passed syntax validation.
Notebooks 03 and 04 were successfully re-executed
using the original software environment, reproducing
all seven archived experimental result tables within
numerical tolerance (rtol=1e-6, atol=1e-8).

Full raw-data execution of notebooks 01 and 02 was
not repeated during this verification.
