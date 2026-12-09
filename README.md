# REFIT Data Cleaning and Washing-Machine Disaggregation

A reproducible and explainable data science project using the REFIT electricity dataset, prepared for the Flock Energy Junior Data Scientist take-home assignment.

The project focuses on cleaning smart-meter data, analysing washing-machine usage across households, and estimating appliance-level power consumption using machine learning.

## Project Overview

This repository contains three notebooks covering the main stages of the assignment:

1. **Raw Data Cleaning:** Inspect and preprocess raw House 1 data, handle duplicates, missing values and irregular timestamps, and resample readings to one-minute intervals.
2. **Washing-Machine EDA:** Analyse washing-machine usage across four households using the official cleaned REFIT dataset. Explore operating patterns, cycle duration, peak power and estimated energy consumption.
3. **Appliance Disaggregation:** Estimate House 3 washing-machine power using whole-home aggregate power with a Decision Tree Regressor and compare its performance against an always-off baseline.

The emphasis is on transparent preprocessing, simple modelling choices and honest evaluation rather than model complexity.

## Repository Structure

```text
REFIT-data-cleaning-and-appliance-disaggregation-project/
│
├── images/
│   ├── hourly_usage.png
│   ├── weekday_usage.png
│   ├── aggregate_vs_washing_machine.png
│   ├── cycle_detection_example.png
│   └── cycle_comparison.png
│
├── notebooks/
│   ├── 01_house1_raw_preprocessing.ipynb
│   ├── 02_washing_machine_eda.ipynb
│   └── 03_appliance_disaggregation.ipynb
│
├── README.md
├── DATA.md
├── RESULTS.md
├── Recommendation.md
└── requirements.txt
```

## Visual Results

### 1. Washing-Machine Usage Patterns

**Hourly usage across households**

![Hourly Usage](images/hourly_usage.png)

**Usage by day of the week**

![Weekday Usage](images/weekday_usage.png)

### 2. Aggregate and Appliance-Level Analysis

**Whole-home aggregate power vs washing-machine power (House 2)**

![Aggregate vs Washing Machine](images/aggregate_vs_washing_machine.png)

**Example of a detected washing-machine operating event**

![Cycle Detection Example](images/cycle_detection_example.png)

### 3. Cycle Characteristics Across Households

**Comparison of median cycle duration, peak power and estimated energy**

![Cycle Comparison](images/cycle_comparison.png)

## Dataset

The project uses the REFIT Electrical Load Measurements dataset from the University of Strathclyde. It contains whole-home aggregate and appliance-level power readings from UK households.

Dataset resources:

- [Raw REFIT Dataset](https://pureportal.strath.ac.uk/files/62090177/REFIT_RAW_081116.7z)
- [Cleaned REFIT Dataset](https://pureportal.strath.ac.uk/files/62090184/CLEAN_REFIT_081116.7z)
- [Official REFIT Dataset Page](https://pureportal.strath.ac.uk/en/datasets/refit-electrical-load-measurements/)

**Note:** The large raw and cleaned dataset archives are not included in this repository. Download and extract them separately. Check the dataset's redistribution terms before sharing the source CSV files.

## Household and Channel Selection

| Section | Dataset | Households | Washing-Machine Channel |
|---|---|---|---|
| Section 1 | Raw REFIT | House 1 | Appliance channels used for cleaning demonstration |
| Section 2 | Official cleaned REFIT | Houses 1, 2, 3 and 5 | H1: Appliance5; H2: Appliance2; H3: Appliance6; H5: Appliance3 |
| Section 3 | Official cleaned REFIT | House 3 | Appliance6 |

House 4 was excluded from the cross-household comparison because it has two mapped washing-machine channels. House 5 was selected instead to maintain one mapped washing-machine channel per selected household.

## Setup and Execution

The notebooks were developed using Google Colab. They can also be executed locally using Jupyter Notebook.

### Install dependencies

```bash
pip install -r requirements.txt
```

### Notebook 01 — Raw House 1 Preprocessing

Required files:

- `RAW_House1_Part1.csv`
- `RAW_House1_Part2.csv`

The notebook inspects timestamps, duplicate records, missing readings, irregular intervals and extreme values before applying the cleaning and one-minute resampling process.

### Notebook 02 — Washing-Machine EDA

Required files:

- `CLEAN_House1.csv`
- `CLEAN_House2.csv`
- `CLEAN_House3.csv`
- `CLEAN_House5.csv`

The notebook uses chunked CSV reading to reduce memory usage and performs household-level washing-machine analysis at one-minute resolution.

### Notebook 03 — Appliance Disaggregation

Required file:

- `CLEAN_House3.csv`

The notebook prepares the House 3 modelling dataset, performs a chronological train-test split, trains the baseline and Decision Tree models, and evaluates their predictions.

Update the file paths in the notebooks according to your local or Google Colab environment.

## Key Assumptions and Methodology

- Power consumption is measured in watts (W), and estimated energy is reported in kilowatt-hours (kWh).
- The analysis is performed at one-minute resolution.
- Section 1 removes exact duplicates, consolidates duplicate timestamps using median aggregation, treats invalid appliance readings as missing, and forward-fills only short gaps up to two minutes. Longer gaps are flagged.
- Section 2 uses a 100 W threshold to identify washing-machine activity.
- Active periods separated by gaps of up to 15 minutes are merged. Events shorter than 15 minutes are excluded, while events longer than 180 minutes are flagged for review.
- Section 3 uses whole-home aggregate power as the only model input and washing-machine power as the prediction target.
- An always-off baseline is compared against a Decision Tree Regressor (`max_depth=8`, `min_samples_leaf=20`).
- A chronological 80:20 train-test split is used without random shuffling.

## Model Evaluation and Trade-offs

The Decision Tree model is intentionally kept simple and explainable.

The evaluation shows mixed performance:

- The Decision Tree achieves lower RMSE and better R² than the always-off baseline.
- However, its MAE is higher than the baseline.
- Active-minute precision and recall are limited.

These results highlight the challenges of estimating individual appliance consumption using only whole-home aggregate power. The model is an initial benchmark and is not considered production-ready.

## Documentation

Additional project details are available in:

- **DATA.md:** Dataset description, data coverage, quality checks and preprocessing decisions.
- **RESULTS.md:** Exploratory analysis findings, cycle comparisons and model evaluation.
- **Recommendation.md:** Practical energy-saving opportunity, proposed pilot measurement approach and limitations.

## AI Tools Disclosure

AI assistance was used to help structure notebook explanations, review code and draft documentation. The analysis decisions, code execution, output review and final interpretations were checked as part of the project.

## Future Improvements

- Validate raw House 1 preprocessing against the official cleaned data.
- Investigate unusually long detected events and data-quality issues, particularly in House 5.
- Add lagged aggregate readings and rolling statistical features to improve appliance estimation.
- Evaluate model performance across additional households.
- Explore more advanced Non-Intrusive Load Monitoring (NILM) techniques.
- Validate the approach using representative Indian household smart-meter data before considering deployment.
