# REFIT Data Cleaning and Washing-Machine Disaggregation

A reproducible, explainable analysis of household electricity data from the REFIT dataset, prepared for the Flock Energy Junior Data Scientist take-home assignment.

## Project overview

This repository contains three notebooks covering the assignment:

1. **Raw-data cleaning:** inspect and preprocess raw House 1 data, then resample to one-minute intervals.
2. **Washing-machine EDA:** compare washing-machine usage across four households using the official cleaned REFIT data.
3. **Appliance disaggregation:** estimate House 3 washing-machine power from whole-home aggregate power using a simple Decision Tree Regressor and compare it with an always-off baseline.

The emphasis is on transparent preprocessing, simple modelling choices and honest evaluation rather than model complexity.

## Repository structure

```text
Flock_REFIT_Disaggregation_Repository/
├── README.md
├── DATA.md
├── RESULTS.md
├── Recommendation.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_house1_raw_preprocessing.ipynb
│   ├── 02_washing_machine_eda.ipynb
│   └── 03_appliance_disaggregation.ipynb
└── results/
    ├── section2/
    │   ├── section2_data_quality.csv
    │   ├── section2_household_comparison.csv
    │   ├── section2_hourly_patterns.csv
    │   ├── section2_weekday_patterns.csv
    │   └── household cycle CSV files
    └── section3/
        └── generated when notebook 03 is run
```

## Dataset

The project uses the REFIT Electrical Load Measurements dataset from the University of Strathclyde. The dataset contains whole-home aggregate and appliance-level power readings from UK households.

Download the raw and official cleaned datasets from the links in the assignment brief / REFIT dataset page:

- Raw REFIT archive: https://pureportal.strath.ac.uk/files/62090177/REFIT_RAW_081116.7z
- Cleaned REFIT archive: https://pureportal.strath.ac.uk/files/62090184/CLEAN_REFIT_081116.7z
- Dataset page: https://pureportal.strath.ac.uk/en/datasets/refit-electrical-load-measurements/

**The large source archives are not included in this repository.** Download and extract them locally. Do not commit raw or cleaned household CSVs to a public repository unless you have confirmed the dataset's redistribution terms.

## Household and channel selection

| Section | Data | Household(s) | Washing-machine channel |
|---|---|---|---|
| 1 | Raw data | House 1 | Appliance channels used for cleaning demonstration |
| 2 | Official cleaned data | Houses 1, 2, 3 and 5 | H1: Appliance5; H2: Appliance2; H3: Appliance6; H5: Appliance3 |
| 3 | Official cleaned data | House 3 | Appliance6 |

House 4 was not selected for the cross-household comparison because it has two mapped washing-machine channels. House 5 was used instead so that each selected household contributes one mapped washing-machine channel.

## Setup

The notebooks were developed for Google Colab. They can also be run locally in Jupyter after installing the requirements.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Upload or place the source CSV files in the expected location before running the notebooks.

### Notebook 01 — Raw House 1 preprocessing

The notebook expects the two raw House 1 files to be available in the working directory / Colab `/content` with the filenames referenced in the first configuration cell:

- `RAW_House1_Part1.csv`
- `RAW_House1_Part2.csv`

Update the file paths in the notebook if your extracted filenames differ.

### Notebook 02 — Washing-machine EDA

Place these official cleaned files in `/content` (or update the file paths in the notebook):

- `CLEAN_House1.csv`
- `CLEAN_House2.csv`
- `CLEAN_House3.csv`
- `CLEAN_House5.csv`

The notebook uses chunked CSV reading to limit memory use and aggregates readings to one-minute intervals.

### Notebook 03 — Appliance disaggregation

Place `CLEAN_House3.csv` in `/content`, or update `DATA_PATH` in the notebook. The notebook builds its one-minute House 3 modelling table, performs a chronological split, trains the baseline and Decision Tree, evaluates the predictions and saves test outputs.

## Key assumptions and design choices

- Power is measured in watts (W); derived energy is reported in kilowatt-hours (kWh).
- The analysis is conducted at one-minute resolution.
- For Section 1, exact duplicate rows are removed, duplicate timestamps are consolidated using a stated aggregation rule, invalid appliance readings are treated as missing, and short gaps are forward-filled only up to the configured limit. Longer gaps are flagged rather than interpreted as observed zero consumption.
- For Section 2, the official cleaned REFIT files are used. Washing-machine activity is defined using a 100 W threshold. Active periods separated by gaps of at most 15 minutes are merged; events shorter than 15 minutes are excluded. Events longer than 180 minutes are flagged for review.
- Section 3 uses only whole-home aggregate power as the input feature. The target is the corresponding washing-machine channel.
- Section 3 uses an always-off baseline and a Decision Tree Regressor (`max_depth=8`, `min_samples_leaf=20`).
- The train/test split is chronological: the first 80% of valid observations are used for training and the final 20% for testing. Missing observations are removed before splitting.
- No random shuffling is used for the time-series evaluation.

## Validation and trade-offs

The chronological split is intended to represent evaluation on later observations and reduce leakage from randomly mixing earlier and later records. It does not establish that the model generalizes to other households; the modelling experiment is limited to House 3.

The Decision Tree is intentionally simple and explainable. The evaluation shows mixed performance: it improves RMSE and R² relative to the always-off baseline but has a higher MAE. Active-minute precision and recall are also limited. These results are reported honestly rather than presenting the model as production-ready.

## AI tools disclosure

AI assistance was used to help structure notebook explanations, review code, and draft documentation. The analysis decisions, code execution, output review and final interpretation should be checked and understood by the author. All results in this repository should be reproducible by running the notebooks against the stated source data.

## Possible improvements

- Validate the House 1 cleaning output against the official cleaned data for the overlapping period.
- Investigate flagged long events and data-quality issues, particularly for House 5.
- Add lagged aggregate readings or rolling statistics and evaluate them using the same chronological split.
- Test the model on additional households and report household-level generalization.
- Consider more robust NILM approaches only after establishing a reliable baseline and evaluation design.
- Validate any customer-facing use case with representative local data before deployment.
