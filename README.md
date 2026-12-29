# Order Cost Estimation: Rule-Based + XGBoost / LightGBM

A two-step cost estimator for manufacturing production orders, scored with MAPE.

## Problem
Estimate the actual cost of a production order before production starts.

## Data
- Dataset: "Manufacturing Production Dataset (Sample)" by findi360 (Kaggle)
- Link: https://www.kaggle.com/datasets/findi360/manufacturing-production-dataset-for-power-bi
- License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
- 2,599 completed production orders, Jan to Jun 2024. The data is synthetic.
- Files are included unmodified in `data/`.

## Method
1. **Rule-based cost:** planned quantity x standard unit cost.
2. **ML correction:** XGBoost and LightGBM predict the ratio of actual cost to rule cost. The final estimate is ratio x rule cost.
3. **Validation:** time-based split (first 80% train, last 20% test). Tuning uses randomised search with time-series cross-validation on the training data only.
4. **No leakage:** only information known before production starts is used. Produced quantity, scrap, run minutes and downtime are excluded.

## Results (test set, 520 orders)

| Model | Test MAPE (%) |
| --- | --- |
| Rule only | 6.21 |
| Rule x correction factor | 4.62 |
| XGBoost direct | 5.31 |
| XGBoost two-step | 4.61 |
| XGBoost two-step tuned | 4.50 |
| LightGBM direct | 5.65 |
| LightGBM two-step | 4.55 |
| LightGBM two-step tuned | 4.49 |

![Model comparison](results/model_comparison.png)

## Findings
- The two-step design beats predicting cost directly.
- ML adds only a small gain over a simple correction factor. The leftover error looks like random noise in synthetic data.

## Limitations
- Synthetic data, one dataset, order-level cost (no part geometry or CAD).

## How to run
1. Open `notebooks/cost_estimation.ipynb` in Google Colab.
2. Upload `data/FactProductionOutput.csv` and `data/DimProduct.csv` to the Colab file panel.
3. Run all cells.
