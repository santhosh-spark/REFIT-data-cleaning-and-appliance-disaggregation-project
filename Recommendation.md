# Recommendation.md — Utility-Facing Summary

## Opportunity: help customers shift flexible washing-machine use

The REFIT analysis found household-specific differences in washing-machine timing. House 3 showed a stronger morning pattern, House 2 showed more afternoon activity, and House 5 had higher active-reading percentages on weekends.

Where a utility offers time-of-use tariffs or has defined peak-demand periods, it could test simple customer prompts encouraging customers to move flexible washing-machine use to lower-cost or lower-demand periods.

Example prompts:
- “Your lower-tariff period starts at 10 PM. Consider running your washing machine then.”
- “You have used more electricity during the peak period this week. Consider shifting flexible loads where convenient.”

These recommendations should be based on reliable customer-specific appliance information and the customer's actual tariff. The current model is not sufficiently accurate to trigger individual appliance alerts.

## How to measure impact

Run a controlled pilot with eligible customers:

1. Collect a baseline period of household and, where available, appliance-level usage.
2. Randomly assign customers to a notification group and a control group.
3. Send off-peak usage prompts only to the notification group.
4. Compare the change in the share of washing-machine cycles occurring during peak periods between groups.
5. Also monitor energy per cycle, total household peak demand and customer opt-outs / complaints.

A proposed pilot target could be a **5-percentage-point reduction** in the share of cycles occurring during peak periods relative to the control group. This is a proposed success criterion, not an outcome measured in this REFIT analysis. The final target and sample size should be informed by baseline data and a statistical power calculation.

## Suitable uses and limits of the current model

The current aggregate-only Decision Tree is an initial benchmark, not a production appliance detector. On House 3 it achieved MAE 45.59 W, RMSE 192.87 W and R² 0.215, compared with baseline MAE 30.50 W, RMSE 219.83 W and R² -0.020. Active-minute precision was 23.9% and recall was 43.7%.

The model reduces RMSE and improves R² relative to the always-off baseline, but its higher MAE and low active detection precision make it unsuitable for automated customer-facing alerts in its current form. It may support experimentation and technical learning, but it requires improvement and validation before operational use.

## Limitations

- **Overlapping appliance signatures:** multiple devices contribute to whole-home aggregate power, making individual appliance loads ambiguous.
- **Missing data:** gaps and outages can distort cycle boundaries and energy estimates. In official cleaned files, some longer gaps may be represented as zero.
- **Household differences:** appliances, programmes, routines and sensor assignments vary. A model trained on one household may not generalize to another.
- **UK-to-India transfer:** REFIT contains UK homes. Indian appliance mixes, washing-machine types, tariffs, voltage conditions, power interruptions and household routines may differ. Local data collection and model validation are required before deployment.

## If only 15-minute or 30-minute readings were available

At one-minute resolution, changes in power can reveal the phases and approximate start and end of a washing-machine event. With 15-minute or 30-minute readings, short peaks and transitions would be averaged out or missed, and a wash cycle would contain only a few observations. This would make precise cycle detection and appliance disaggregation much harder, especially when multiple appliances operate simultaneously. Broader daily or weekly consumption trends could still be studied, but detailed appliance-cycle analysis would be less reliable.

## Recommendation

Start with a controlled off-peak usage pilot using high-quality appliance-level measurements or a validated appliance model. Do not deploy the current aggregate-only Decision Tree for individual customer alerts. Before wider use, improve temporal modelling, validate on multiple households, and test on representative Indian smart-meter data.
