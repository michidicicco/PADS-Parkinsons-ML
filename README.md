# Notebooks

Run the analysis notebooks in the following order:

1. `01_data_exploration.ipynb` — explore participant metadata, condition distributions, task structure, and representative raw accelerometer/gyroscope signals.
2. `02_feature_extraction.ipynb` — convert raw smartwatch recordings into 96 statistical and frequency-domain features per recording.
3. `03_model_training.ipynb` — develop Logistic Regression, Support Vector Machine, and Random Forest models while preserving participant identity during train/test splitting.
4. `04_model_evaluation.ipynb` — perform the final 5-fold participant-grouped evaluation with nested threshold selection, task-specific analysis, and Random Forest feature-importance analysis.

The raw PADS dataset is expected locally under `data/PADS/` and is not committed to this repository.

## Reproducing the analysis

Use Python 3.12.3 and the pinned packages in [requirements.txt](../requirements.txt), especially scikit-learn 1.4.2. From the repository root:

```bash
python -m pip install -r requirements.txt
cd notebooks
python -m notebook
```

Select the matching Python kernel. Restart the kernel and run all cells in each notebook in numerical order. For model-only reproduction, run notebooks 03 and 04 directly using the included `data/pads_recording_features.csv`. For full raw-data reproduction, download PADS as described in [the data README](../data/README.md), then run notebooks 01–04. Notebook 02 writes a regenerated CSV to `outputs/tables/`; notebooks 03 and 04 prefer that copy when available. Notebook 03 is preliminary; notebook 04 generates the final report results. Output tables are saved to `outputs/tables/` and plots are displayed inline. Run in a separate repository copy to preserve the archived tables.

The original Python 3.12.3 environment successfully executed notebooks 03 and 04 from the processed feature data and reproduced all seven archived result CSVs within numerical tolerance. All four notebooks passed syntax validation. See the [reproducibility section](../README.md#reproducibility) for verification scope and package versions.
