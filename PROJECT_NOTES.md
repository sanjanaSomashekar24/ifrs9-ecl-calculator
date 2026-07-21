# IFRS 9-Style Expected Credit Loss Calculator — Project Notes

Educational implementation of IFRS 9 ECL mechanics (PD × LGD × EAD, staging,
12-month vs lifetime ECL) on public credit data, with every modelling decision documented.

**Data:** "Give Me Some Credit" (Kaggle, 2011). 150,000 borrowers, 10 features,
target `SeriousDlqin2yrs` = 90+ days delinquency within 2 years. Portfolio default
rate: 6.68%. Data is not committed to this repo; download `cs-training.csv` from
the Kaggle competition page into `data/`.

## Decision log

### D1 — Horizon conversion (24-month label vs 12-month PD)
The label is default within **24 months**; IFRS 9 Stage 1 needs a **12-month PD**.
Chosen: annualize under a constant-hazard assumption: `PD_12m = 1 − (1 − PD_24m)^(1/2)`
— the same survival logic behind IFRS 9 lifetime PD term structures, flattened.
Known limitation: real hazard isn't constant; with one 24-month label we can't
estimate the shape. Check: 6.68% (2y) → 3.40% (12m), slightly above half, as
survival logic requires (PD_2y = 2·PD_1y − PD_1y²).

### D2 — Utilization outliers
A ratio column with max 50,708. Measured first: 3,321 rows > 1 (2.2% — plausibly
real over-limit borrowers, genuine risk signal); 241 rows > 10 (0.16% — clearly
erroneous). Chosen: **cap at 10** — keep mild over-limit as signal, remove the absurd.
Alternatives: cap at 1.0 (discards real signal); winsorize p99 (~cap at 1.09, same loss).

### D3 — Impossible age
One row with age 0 (n=1 of 150,000). Chosen: **drop age < 18**. The size of the
problem determines the size of the response.

### D4 — Missing income
19.8% of `MonthlyIncome` missing (~30K rows). Chosen: **median imputation + binary
`MonthlyIncome_missing` flag** — dropping 20% of rows wastes data and risks bias;
the flag lets the model learn whether non-reporting itself predicts default.
`NumberOfDependents` (~2.6% missing) filled with 0, no flag at that rate.

### D5 — Train/test split
Stratified random 70/30 (random_state=42), preserving the 6.7% default rate in both.
Real monitoring uses out-of-time splits; this dataset has no date column — documented
limitation.

### D6 — No class rebalancing
Logistic regression **without** `class_weight='balanced'`. Rebalancing inflates
predicted probabilities and destroys calibration — IFRS 9 needs calibrated PD
*levels*, not just ranking. Verified: mean predicted PD 0.0665 vs actual 0.0668.

### D7 — Special codes in past-due counts (data-quality finding)
All three past-due columns contain values **96/98** while real counts top out at
11–17 — codes masquerading as numbers (likely collection / no-data statuses; no
authoritative dictionary, which in a bank would itself be escalated). Chosen:
**cap counts at 20**.

**Impact of the D7 fix:**

| Metric | Before | After |
|---|---|---|
| AUC | 0.7621 | 0.8193 |
| Gini | 0.5243 | 0.6386 |
| Mean predicted PD | 0.0664 | 0.0665 |
| Actual default rate | 0.0668 | 0.0668 |

One data-quality remediation lifted discrimination by ~11 Gini points with zero
calibration impact — a worked example of why monitoring checks data quality first.

## Model summary
Logistic regression (scaled, max_iter=1000), 11 features. **AUC 0.819 / Gini 0.639**
on the 30% holdout — in line with published LR benchmarks (~0.81) for this dataset.
Portfolio calibration: 6.65% predicted vs 6.68% realised. Chosen for interpretability
and calibration, mirroring regulatory PD practice; WOE-binned scorecard or a
gradient-boosting challenger are natural extensions.

## Rating grades
8 grades (A–H) on log-spaced 2-year-PD edges [0, .005, .01, .02, .04, .08, .15, .30, 1.0]
— finer at the safe end, like real masterscales. Per-grade predicted PD vs realised
default rate = the calibration backtest by grade. Each borrower's 2-year PD is
annualized per D1.

## Next steps
LGD/EAD assumptions (illustrative, documented) → SICR staging (Stages 1/2/3) →
12-month vs lifetime ECL → provisioning impact of stage migration.

## Disclaimer
Educational implementation of the mechanics. Real IFRS 9 involves forward-looking
macro scenarios, discounting, segment-level LGD/EAD models and governance far beyond
this scope. Parameters are illustrative, not calibrated for any real portfolio.

## Results (holdout, 45,000 borrowers)

Stage distribution: 73% / 22% / 5% (Stages 1/2/3) — riskier than a typical
mortgage book (~90/8/2), consistent with unsecured consumer credit.

Portfolio ECL: €18.7M on €450M exposure → coverage ratio 4.16%. Elevated vs
bank norms (<1%) due to portfolio mix and the uniform-EAD assumption (D9),
which overweights the risky tail.

**Cliff effect, demonstrated:** the riskiest Stage-1 borrower (PD_12m 4.1%,
PD_2y 8.0%) carries €184 of provision in Stage 1; if SICR triggers, Stage 2
lifetime ECL is €360 — provisions nearly double from one staging decision,
with no change in the borrower's risk. This is the mechanism behind IFRS 9
provision volatility at portfolio scale.

## Calibration backtest findings (by grade)

- Grades A–B too thin to backtest classically (n=56/62, 0–1 defaults) — the
  low-default-portfolio case where a Jeffreys test is the appropriate tool.
- Grade-level miscalibration at the risky tail (G: predicted 20.1% vs realised
  37.5%) despite near-perfect portfolio central tendency (6.65% vs 6.68%) —
  errors cancel in the mean, which is why monitoring backtests per grade.
- Realised default rates climb monotonically C→H (1.0% → 53.2%): ranking holds.