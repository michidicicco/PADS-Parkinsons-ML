# Notebooks

Run the analysis notebooks in the following order:

1. `01_data_exploration.ipynb` — explore participant metadata, condition distributions, task structure, and representative raw accelerometer/gyroscope signals.
2. `02_feature_extraction.ipynb` — convert raw smartwatch recordings into 96 statistical and frequency-domain features per recording.
3. `03_model_training.ipynb` — develop Logistic Regression, Support Vector Machine, and Random Forest models while preserving participant identity during train/test splitting.
4. `04_model_evaluation.ipynb` — perform the final 5-fold participant-grouped evaluation with nested threshold selection, task-specific analysis, and Random Forest feature-importance analysis.

The raw PADS dataset is expected locally under `data/PADS/` and is not committed to this repository.

## Reproducing the analysis

Install dependencies from the repository root with `python -m pip install -r requirements.txt`, then launch Jupyter from `notebooks/`. Run notebooks 03 and 04 directly using the included `data/pads_recording_features.csv`, or download raw PADS as described in [the data README](../data/README.md) and run notebooks 01–04 in order. Notebook 02 writes a regenerated CSV to `outputs/tables/`; notebooks 03 and 04 prefer that copy when available. Notebook 04 generates the final report results; notebook 03 is preliminary. Output tables are saved to `outputs/tables/` and plots are displayed inline.
