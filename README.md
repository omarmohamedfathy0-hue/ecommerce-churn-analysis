# E-commerce churn analysis

Can shopping behavior help a retention team decide which 800 customers to contact first?

**The ranking underperformed random selection on this exercise.** The highest-scoring 800 customers included 118 churners. Random selection would reach about 138 on average. These results do not justify targeting a coupon campaign with this model.

## Results on the training exercise

| Measure | Result |
|---|---:|
| Customers retained for analysis | 8,000 |
| Churners | 1,377 (17.21%) |
| Average precision | 0.1627 |
| ROC AUC | 0.4783 |

| Share contacted | Customers | Churners reached | Precision | Recall |
|---|---:|---:|---:|---:|
| 5% | 400 | 58 | 14.50% | 4.21% |
| 10% | 800 | 118 | 14.75% | 8.57% |
| 20% | 1,600 | 232 | 14.50% | 16.85% |

Among 1,199 customers who filed a complaint, 16.68% churned. Among the other 6,801, 17.31% churned. The small difference cannot establish the effect of a complaint or a support intervention.

## Data quality

The input contained 8,080 rows, including 80 duplicates. No conflicting customer IDs remained after deduplication. Missing values affected app usage (120), order counts (80), cashback (50) and payment preferences (70). The parser treats values such as `14.5%` and `14.5` as the same number of percentage points. The analysis retains 39 cashback observations outside the 1.5 × IQR fences. A rare binary value can also fall outside those fences, so this diagnostic should only inform review of continuous features.

Use a local copy of the e-commerce exercise CSV with a header, a stable `CustomerID` and a `Churn` label of 1 for churn or 0 for retention. The exercise defines churn in terms of purchase inactivity. The model excludes `DaySinceLastOrder` because it could reveal the outcome directly.

- Numeric fields include `HourSpendOnApp`, `NumberOfDeviceRegistered`, `SatisfactionScore`, `NumberOfAddress`, `Complain`, `OrderAmountHikeFromLastYear`, `CouponUsed`, `OrderCount` and `CashbackAmount`.
- Categorical fields include `CityTier`, `PreferredLoginDevice` and `PreferredPaymentMode`.

## Reproduce the analysis

Use Python 3.12 in a clean virtual environment. The original CSV stays local. The seven tests use synthetic records and can run without that file.

```sh
python -m pip install -r requirements.txt
python -m unittest -v
python churn.py data/ecommerce_customer_churn.csv --output runs/metrics.json
```

Compare the generated report with [the saved run](reports/metrics.json). It includes the cleaning audit, numeric quartiles, segment counts and eight outreach budgets.

## Evaluation design

Each customer appears once. Five shuffled, stratified folds (seed 42) produce one held-out score per customer. Each fold learns its own numeric medians, standardization and one-hot encoding. Missing categories receive a separate value. Logistic regression uses only the listed features.

Precision measures the share of contacted customers who churned. Recall measures the share of all churners reached. Lift divides precision by cohort prevalence. Segment tables omit groups smaller than 20 customers, and the report excludes customer identifiers and individual predictions.

The exercise provides a single snapshot. Future performance needs a dated holdout, and the effect of outreach needs a controlled experiment.
