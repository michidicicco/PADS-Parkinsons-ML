# Data

This project uses the **Parkinson’s Disease Smartwatch (PADS) dataset**, a publicly available dataset of smartwatch accelerometer and gyroscope recordings.

## Source

Varghese, J., Brenner, A., Fujarski, M., van Alen, C. M., Plagwitz, L., & Warnecke, T.  
**Machine Learning in the Parkinson’s disease smartwatch (PADS) dataset.**  
*npj Parkinson’s Disease*, 10, 9 (2024).  
DOI: **10.1038/s41531-023-00625-7**

Dataset citation: Varghese, J., Brenner, A., Plagwitz, L., van Alen, C., Fujarski, M., & Warnecke, T. *PADS - Parkinsons Disease Smartwatch dataset*. PhysioNet. https://doi.org/10.13026/m0w9-zx22

The feature CSV is derived from PADS and must be used and redistributed in accordance with the source dataset license and attribution requirements. See the [original dataset page](https://doi.org/10.13026/m0w9-zx22) for the applicable license.

## Dataset License

The processed feature dataset is derived from PADS
v1.0.0 (DOI: 10.13026/m0w9-zx22) through cohort
selection and statistical and frequency-domain
feature extraction.

The derived dataset is distributed under the
[CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Attribution to the original dataset authors is
required, and commercial use is not permitted
under this license.

## Cohort Used in This Project

The full PADS dataset contains 469 participants representing Parkinson’s disease, healthy controls, and other neurological diagnoses. The primary analysis in this repository includes only Parkinson’s disease and healthy-control participants:

- 276 Parkinson’s disease participants
- 79 healthy controls
- 355 participants total
- 11 standardized motor tasks
- left- and right-wrist recordings
- 7,810 total recordings

## Local Data Structure

The raw PADS dataset is intentionally **not committed to GitHub**. After downloading it from the original source, place it locally under:

```text
data/PADS/
```

Extract the archive so `data/PADS/patients/` and `data/PADS/movement/` exist. Raw data are required for notebooks 01 and 02 only.

## Model-Ready Data

This repository includes the processed dataset used for machine-learning analysis:

```text
data/pads_recording_features.csv
```

The CSV is derived from the original PADS recordings using `02_feature_extraction.ipynb`: the cohort is restricted to Parkinson’s disease and healthy controls, and 96 statistical and frequency-domain features are extracted per wrist recording. Notebook 02 writes a regenerated copy to `outputs/tables/pads_recording_features.csv`. Notebooks 03 and 04 use the regenerated copy if present, otherwise they read the included CSV. It contains 7,810 recording-level observations, participant/task/wrist metadata, class labels, and 96 sensor-derived numerical predictors.

Quality checks in the feature-extraction workflow confirmed that the final labeled dataset contained no missing labels, NaN numerical values, or infinite numerical values.

The original raw PADS dataset is not redistributed in this repository and should be obtained from the original source listed above.
