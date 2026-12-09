# DATA.md — Data Coverage, Quality and Preprocessing

## Dataset source and structure

The project uses the REFIT Electrical Load Measurements dataset from the University of Strathclyde. REFIT contains whole-home aggregate power and appliance-level readings for UK households. The source data is sampled at approximately eight-second intervals; this project converts the relevant analysis data to one-minute resolution.

Source links:

- Raw REFIT archive: https://pureportal.strath.ac.uk/files/62090177/REFIT_RAW_081116.7z
- Official cleaned REFIT archive: https://pureportal.strath.ac.uk/files/62090184/CLEAN_REFIT_081116.7z
- Dataset page: https://pureportal.strath.ac.uk/en/datasets/refit-electrical-load-measurements/

## Data used

| Section | Source | Household(s) | Purpose |
|---|---|---|---|
| 1 | Raw REFIT | House 1, two overlapping parts | Inspect timestamps, duplicates, gaps and extreme values; preprocess to one minute |
| 2 | Official cleaned REFIT | Houses 1, 2, 3 and 5 | Washing-machine availability, usage patterns and cycle comparison |
| 3 | Official cleaned REFIT | House 3 | Estimate washing-machine power from aggregate power |

Washing-machine channel mapping used in Sections 2 and 3:

| Household | Channel |
|---|---|
| House 1 | Appliance5 |
| House 2 | Appliance2 |
| House 3 | Appliance6 |
| House 5 | Appliance3 |

House 4 was excluded from the four-house comparison because two washing-machine channels were mapped in that household. House 5 was selected instead to keep one mapped washing-machine channel per selected household.

## Section 1 — Raw House 1 inspection

Two raw files were used:

- Part 1: 4,377,877 rows; 9 October 2013 to 1 October 2014.
- Part 2: 4,140,886 rows; 27 June 2014 to 10 July 2015.

The files overlap in calendar time. The combined raw data was sorted by timestamp before resampling.

Inspection findings recorded during the analysis:

| Check | Finding |
|---|---|
| Typical sampling interval | Median approximately 7 seconds; mean approximately 7.12 seconds |
| Duplicate timestamps | Part 1 contained substantial repeated timestamps; Part 2 also contained duplicates |
| Conflicting duplicate readings | Some repeated timestamps had different readings |
| Gaps | 4,037 intervals exceeded one minute; 530 exceeded two minutes |
| Longest gap | Approximately 59,907 minutes (about 41.6 days) |
| Missing values after timestamp consolidation | Aggregate 2.35%; appliance channels varied, with Appliance9 approximately 23.15% |
| Implausible appliance readings | 3,510 readings above 4,000 W across the nine appliance channels |

The raw-file inspection also found that the `Time` and `Unix` fields were not perfectly interchangeable: the offset was observed as zero or one second, and some Unix timestamps mapped to multiple Time values. The notebook uses the parsed `Time` field as the time index for resampling.

## Section 1 — Cleaning decisions

The implemented House 1 pipeline follows these decisions:

1. Parse timestamps and sort chronologically.
2. Remove exact duplicate rows.
3. Consolidate remaining duplicate timestamps using the median, so conflicting repeated readings are not arbitrarily selected.
4. Treat negative readings and appliance readings above the 4,000 W sensor limit as missing rather than zero. This avoids interpreting invalid measurements as appliance-off.
5. Resample to one-minute intervals using the median.
6. Forward-fill only short gaps up to two minutes.
7. Retain flags for missing values / longer gaps rather than filling long outages.
8. Plot aggregate and appliance channels before and after preprocessing.

The official cleaned REFIT processing has its own rules. The assignment guide notes that official cleaning merges duplicate timestamps, sets appliance readings above 4,000 W to zero, forward-fills gaps shorter than two minutes, and sets longer gaps to zero. The raw House 1 exercise is a simplified, documented pipeline and is not intended to reproduce every official cleaning operation.

**Remaining concern:** the House 1 notebook should be run end-to-end against the original two raw files. A comparison with official cleaned House 1 over the overlapping period is a useful additional validation step.

## Section 2 — Official cleaned data coverage

The following values were calculated from the selected official cleaned files after one-minute resampling. Missing percentages are based on the resulting continuous one-minute index. Zero and active percentages use valid washing-machine observations only.

| House | Start | End | One-minute bins | Missing WM (%) | Zero among valid (%) | >100 W among valid (%) | Valid days | Candidate events | Events >180 min |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 2013-10-09 | 2015-07-10 | 920,091 | 12.64 | 97.78 | 1.17 | 579 | 384 | 2 |
| 2 | 2013-09-17 | 2015-05-28 | 889,078 | 24.62 | 94.44 | 2.02 | 491 | 411 | 0 |
| 3 | 2013-09-25 | 2015-06-02 | 885,095 | 11.38 | 93.33 | 3.64 | 562 | 651 | 2 |
| 5 | 2013-09-26 | 2015-07-06 | 933,593 | 9.34 | 52.21 | 4.30 | 628 | 698 | 45 |

The high non-zero share in House 5 includes low readings around 3 W. Therefore, the proportion above the 100 W activity threshold is more useful for comparing active-level usage than the raw non-zero percentage.

### Cycle definition

A candidate operating event is defined as follows:

- A minute is active when washing-machine power is greater than 100 W.
- Active periods separated by no more than 15 minutes are merged.
- Events shorter than 15 minutes are excluded.
- Events longer than 180 minutes are flagged for review, not automatically treated as confirmed cycles.

This is a heuristic for exploratory comparison. The resulting events are candidate operating events, not verified complete wash cycles.

### Cycle comparison

After excluding events flagged as longer than 180 minutes, the reported median cycle characteristics were:

| House | Included candidate events | Median duration (min) | Median peak power (W) | Median estimated energy (kWh) | Long events flagged |
|---:|---:|---:|---:|---:|---:|
| 1 | 382 | 32 | 2,345 | 0.317 | 2 |
| 2 | 411 | 50 | 2,070 | 0.513 | 0 |
| 3 | 649 | 62 | 1,956 | 0.557 | 2 |
| 5 | 653 | 40 | 2,073 | 0.281 | 45 |

Energy is estimated by summing one-minute power readings over the detected event and converting watt-minutes to kWh. This is approximate, especially where data is missing or short inactive gaps are merged into an event.

### Remaining Section 2 concerns

- House 2 has the highest missing washing-machine share.
- House 5 has many events longer than 180 minutes; its event boundaries should be interpreted cautiously.
- Household differences in appliance models, routines and channel assignment may affect comparisons.
- Hour-of-day and weekday charts show the percentage of valid one-minute readings above 100 W, not the percentage of cycles.

## Section 3 — Modelling data

House 3 was selected for the initial disaggregation model.

- Input: `Aggregate` power (W).
- Target: House 3 washing-machine channel `Appliance6` (W).
- Resolution: one minute.
- Original one-minute rows: 885,095.
- Valid rows after removing rows missing either input or target: 784,402.
- Missing share in the original one-minute series: approximately 11.38%.
- Train/test split: first 80% of valid observations for training (627,521 rows), final 20% for testing (156,881 rows).
- Training period: 25 September 2013 to 27 January 2015.
- Testing period: 27 January 2015 to 2 June 2015.

The split is chronological, not randomly shuffled. The model uses only aggregate power as an input; other appliance channels are not used.

## Data limitations

1. The source includes missing observations and outages.
2. Official cleaning may represent some longer gaps as zero, which can be indistinguishable from genuine off readings.
3. REFIT aggregate and appliance readings can have timing and measurement differences.
4. Some appliance channels may include multiple devices or appliance connections may change.
5. Household and appliance behaviour varies, limiting generalization.
6. REFIT represents UK homes; direct transfer to Indian households requires local validation.
