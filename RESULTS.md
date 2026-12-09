# RESULTS.md — Exploratory Analysis and Model Evaluation

## 1. Section 1 — Raw House 1 preprocessing

The raw House 1 files contained overlapping coverage, repeated timestamps, irregular sampling intervals, missing readings and implausible appliance values. The preprocessing notebook parses and sorts timestamps, removes exact duplicate rows, consolidates repeated timestamps, treats invalid appliance readings as missing, resamples to one-minute resolution and forward-fills only short gaps up to two minutes. Longer gaps are retained as missing / flagged rather than being silently filled.

The notebook includes before-and-after views of aggregate power and appliance channels. See `notebooks/01_house1_raw_preprocessing.ipynb` for the detailed inspection and plots. Exact summary figures and decisions are documented in `DATA.md`.

## 2. Section 2 — Washing-machine EDA

### Data availability

Four households were analysed using the official cleaned REFIT files: Houses 1, 2, 3 and 5. Each contributes one mapped washing-machine channel. House 4 was excluded because it has two mapped washing-machine channels.

The continuous one-minute series contains between 885,095 and 933,593 minute bins per selected household. House 2 has the largest missing share (24.62%); House 5 has the lowest (9.34%).

### Cycle detection method

A minute is considered active when washing-machine power exceeds 100 W. Active periods separated by no more than 15 minutes are merged, and events shorter than 15 minutes are excluded. Events longer than 180 minutes are flagged for review.

This provides a transparent heuristic for candidate operating events. It does not guarantee that every detected event corresponds to one complete wash programme.

### Cycle characteristics

| House | Candidate events retained for comparison | Median duration (min) | Median peak power (W) | Median estimated energy (kWh) | Long events flagged |
|---:|---:|---:|---:|---:|---:|
| 1 | 382 | 32 | 2,345 | 0.317 | 2 |
| 2 | 411 | 50 | 2,070 | 0.513 | 0 |
| 3 | 649 | 62 | 1,956 | 0.557 | 2 |
| 5 | 653 | 40 | 2,073 | 0.281 | 45 |

House 2 has the longest median event duration among the four? **No**: House 3 has the longest median duration (62 minutes), followed by House 2 (50 minutes). House 1 has the highest median peak power (2,345 W). House 3 has the highest median estimated energy per event (approximately 0.557 kWh). House 5 has many long events flagged for review, so its cycle statistics require additional caution.

### Usage timing

The hourly chart shows different household profiles. House 3 has a pronounced morning concentration, with active readings particularly high around 8–10 AM. House 2 shows higher activity in the afternoon, including a local peak around 3 PM. House 5 has activity spread across the day and elevated readings around midday.

The weekday chart shows House 5 with higher active-reading percentages on Saturday and Sunday. House 3 has stronger activity early in the week. These are household-specific descriptive patterns, not population-wide conclusions.

The hourly and weekday percentages are calculated as the share of valid one-minute readings above 100 W. They should not be described as the percentage of wash cycles.

### Aggregate and appliance trace

The representative 24-hour House 2 plot shows that washing-machine activity can coincide with large increases in whole-home aggregate power. The aggregate also contains other appliance loads, so not every aggregate peak can be attributed to the washing machine.

The example detected House 2 event lasts approximately 88 minutes. It contains an initial high-power phase followed by intermittent lower-power activity. This illustrates why short inactive gaps may be merged when defining candidate operating events.

### Section 2 conclusion

Washing-machine use varies across the selected households in timing, duration, peak power and estimated energy. These observations motivate appliance-level estimation from aggregate readings, while the missing data and long-event flags show why the results should be interpreted cautiously.

## 3. Section 3 — Appliance disaggregation

### Model setup

House 3 was used for a simple aggregate-only benchmark:

- Input: whole-home aggregate power (W).
- Target: washing-machine power (W).
- Model: Decision Tree Regressor (`max_depth=8`, `min_samples_leaf=20`).
- Baseline: always predict 0 W.
- Split: first 80% of valid observations for training and final 20% for testing, in chronological order.

The valid modelling table contains 784,402 observations. The training set contains 627,521 observations and the test set contains 156,881 observations.

### Regression metrics

| Metric | Always-off baseline | Decision Tree |
|---|---:|---:|
| MAE (W) | 30.503 | 45.593 |
| RMSE (W) | 219.834 | 192.872 |
| R² | -0.020 | 0.215 |

The Decision Tree has lower RMSE and better R², but higher MAE. This is a mixed result. The always-off baseline performs well on MAE because washing-machine power is zero for many minutes. The Decision Tree reduces some larger errors and explains some variation, but does not outperform the baseline on every metric.

### Active-minute detection

Using 100 W as the active threshold:

| Metric | Decision Tree |
|---|---:|
| Precision | 0.239 |
| Recall | 0.437 |
| F1-score | 0.309 |

Confusion matrix:

| | Predicted inactive | Predicted active |
|---|---:|---:|
| Actual inactive | 142,309 | 8,485 |
| Actual active | 3,424 | 2,663 |

The model has low precision and moderate-to-low recall for active-minute detection. It produces many false alarms and misses a substantial share of actual active minutes.

### Failure cases and limitations

1. **Overlapping appliance signatures:** the aggregate signal combines multiple appliances, so similar aggregate values can correspond to different appliance combinations.
2. **Imbalanced target:** the washing machine is inactive for many minutes, which makes the always-off baseline competitive on MAE and makes active periods harder to identify.
3. **Limited input information:** the model uses only the current aggregate reading and does not use temporal context.
4. **Household generalization:** the model was trained and tested on one household, so it has not demonstrated performance on unseen households.

### Section 3 conclusion

The Decision Tree is a simple and explainable benchmark, but the active detection results are not sufficient for automated customer-facing appliance alerts. A next iteration could add lagged aggregate readings or rolling features, evaluate a tree ensemble and test generalization across households using a household-based split.

## 4. Reproducibility

Run the three notebooks in order after downloading and extracting the raw and official cleaned REFIT files. The notebooks generate plots and metrics; Section 2 also exports the data-quality, cycle and usage-pattern tables under `results/section2/` when run in the configured environment.
