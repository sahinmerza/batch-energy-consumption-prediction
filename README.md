# Batch Energy Consumption Prediction

Energy consumption can vary considerably between production batches depending on operating conditions, utility usage and equipment runtime. This project explores whether these factors can be used to estimate the total energy consumed by individual batches in a chemical manufacturing plant.

Batch setup information, utility meter readings and equipment runtime logs are cleaned, aggregated and combined into a single batch-level dataset. Four regression models are trained and compared to identify the most suitable approach for estimating energy consumption.

The project uses synthetic chemical plant data and explores how machine learning can support energy monitoring, utility cost estimation and process efficiency analysis.

## Data

The five CSV files are included in `data/`. Tables are joined on `batch_id`.

| Dataset | Description |
|---|---|
| `batch_setup_master.csv` | Batch setup, product line, shift, operator experience and target batch size |
| `utility_meter_logs.csv` | Steam usage and electricity draw readings |
| `equipment_runtime_logs.csv` | Equipment runtime and maintenance flags |
| `energy_consumption_kwh_labeled.csv` | Energy consumption for 209 labelled batches |
| `energy_consumption_kwh_to_predict.csv` | 36 batches requiring predictions |

## Methodology

- Cleaned missing operator experience values and treated negative electricity readings as invalid.
- Aggregated steam usage and electricity draw by batch using mean, median, minimum and maximum.
- Aggregated equipment runtime, maintenance flags and distinct equipment types.
- Joined the tables to obtain 15 input features per batch, excluding the batch identifier.
- Split 209 labelled batches into 167 training and 42 validation samples.
- Used scikit-learn pipelines with numeric imputation, MinMax scaling and one-hot encoding. Scaling and encoding are fitted within each cross-validation fold.
- Tuned four regression models using five-fold GridSearchCV and RMSE scoring.

## Exploratory analysis

Median electricity draw had the strongest observed correlation with energy consumption (Pearson r = 0.719). Average energy consumption was similar across product lines.

![Electricity draw vs energy consumption](images/electricity_vs_energy.png)

## Model results

| Model | CV RMSE (kWh) | Validation RMSE (kWh) | Validation MAE (kWh) | Validation R² |
|---|---:|---:|---:|---:|
| Random Forest | 391.70 | **289.13** | **224.69** | **0.506** |
| Ridge | 351.41 | 298.75 | 251.96 | 0.472 |
| Lasso | 343.57 | 298.86 | 245.32 | 0.472 |
| Linear Regression | 342.14 | 303.25 | 253.47 | 0.456 |
| Mean baseline | — | 420.01 | 322.72 | -0.043 |

Random Forest was selected based on validation RMSE, which was 31.2% lower than the mean baseline. Linear Regression had the lowest cross-validation RMSE, so the model ranking may vary with the split.

The selected Random Forest uses 300 trees, unrestricted maximum depth and a minimum leaf size of 4.

![Random Forest feature importance](images/feature_importance.png)

Median electricity draw accounted for approximately 51% of the fitted forest's impurity-based feature importance. This is not a causal estimate.

The final pipeline is refitted on all 209 labelled batches and generates predictions for all 36 unlabelled batches.

## Limitations

- The dataset is small and there is no independent test set after model selection.
- The prediction timestamp is not defined. Utility and runtime records are assumed available at prediction time; this must be checked before using the model for early forecasting.
- Electricity draw (kW) and energy consumption (kWh) are different quantities. The target-generation formula is not supplied, so this is a statistical model rather than a physical energy balance.
- Operator experience is imputed before splitting; the notebook reports identical full-data and training medians (11 years) for this split. Moving this step into the pipeline would improve the general workflow.

## Running the notebook

From the repository root:

```bash
pip install -r requirements.txt
jupyter notebook batch_energy_prediction.ipynb
```

Run all cells to generate `outputs/energy_consumption_kwh_predictions.csv` and the fitted model pipeline (`outputs/energy_consumption_model.pkl`). The model file is excluded from Git.

## Tools

Python, Pandas, NumPy, Matplotlib, scikit-learn, Jupyter Notebook.
