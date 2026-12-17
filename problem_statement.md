# Predicting Energy Consumption per Production Batch

**Stream:** ProcessSafety  |  **Task type:** Regression


## Background

Bluewater Process Plant runs continuous chemical production units and wants to control rising utility costs. The plant engineering team wants a model that predicts `energy_consumption_kwh` for each production batch, using batch setup data, utility meter logs, and equipment runtime logs.

## Your Deliverable

Build a regression model predicting `energy_consumption_kwh` for each batch using the batch master data, utility meter logs, and equipment runtime logs.

## Files Provided

- `batch_setup_master.csv`
- `utility_meter_logs.csv`
- `equipment_runtime_logs.csv`
- `energy_consumption_kwh_labeled.csv`
- `energy_consumption_kwh_to_predict.csv`

All tables that share the `batch_id` column can be joined on it. Not every
file is already clean or already in the shape you need -- inspect each one
before you start modeling.

Predictions are required for every `batch_id` listed in the
`*_to_predict.csv` file (these entities have no label in the training data).

## Suggested Steps

1. Load and inspect all three tables; identify shared key `batch_id`.
2. Aggregate `utility_meter_logs` per batch (sum/mean of steam usage, electricity draw).
3. Aggregate `equipment_runtime_logs` per batch (total runtime, maintenance flag count).
4. Merge aggregated features with `batch_setup_master` on `batch_id`.
5. Handle missing values (operator_experience_years, steam_usage_kg readings).
6. Min-max normalize numeric features before modeling.
7. Merge in the labeled outcomes file for training; predict for ids in `_to_predict.csv`.
8. Train a regression model and report RMSE/MAE on a validation split.

## Notes

- At minimum, apply min-max normalization to your numeric features before
  modeling; you're welcome to also explore standardization and compare.
- Document your merge keys, cleaning decisions, and any assumptions in your
  submission.
