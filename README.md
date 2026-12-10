# Predicting the Severity of Healthcare Data Breaches with Imbalance-Aware, Explainable Machine Learning

**Author:** Kutub Uddin Apu

This repository holds the code and results for a pilot study of 8,070 healthcare data breaches reported to the U.S. Department of Health and Human Services (HHS) between 2009 and 2026. It accompanies my writing sample, which extends a risk management plan from my M.S. course in Cybersecurity Management at Lamar University.

## Research question

How effectively can explainable machine learning models predict the severity of reported healthcare data breaches, and which incident and organizational characteristics are most strongly associated with severe breaches?

## Data

The data comes from the HHS Office for Civil Rights Breach Portal, which lists breaches affecting 500 or more individuals. The raw files are not included here; see [`data/README.md`](data/README.md) for how to download them.

- 8,070 breaches after combining the open and archived lists and removing duplicates
- **Severe** = more than 10,000 individuals affected (34.6% of breaches)
- A stricter check uses more than 50,000 individuals affected

## Method

- **Features:** only information known when a breach is reported: breach type, location of the breached information, covered entity type, business associate involvement and state (37 features). The number affected (it defines the outcome) and the narrative description (written after investigation) are left out to avoid leakage.
- **Time-based split:** train on breaches reported before 2022 (4,436; 28.2% severe), test on 2022 to 2026 (3,634; 42.3% severe).
- **Models:** logistic regression, random forest and XGBoost, each with no imbalance handling, class weights and SMOTE.
- **Evaluation:** precision, recall, F1 and PR-AUC. A random model's PR-AUC equals the severe share in the test set (0.423).
- **Robustness:** bootstrap 95% confidence intervals (1,000 resamples), decision thresholds tuned on 2019 to 2021 only, and the stricter 50,000 cutoff.
- **Explanation:** SHAP values for the best tree model (XGBoost with class weights).

## Key results

| Model | Imbalance strategy | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | None | 0.567 | 0.553 | 0.560 | 0.546 |
| Logistic Regression | SMOTE | 0.479 | 0.923 | 0.631 | 0.544 |
| XGBoost | Class weight | 0.476 | 0.902 | 0.623 | 0.541 |
| Random Forest | Class weight | 0.482 | 0.925 | 0.633 | 0.534 |

Full results for all nine models are in [`results/results_table.csv`](results/results_table.csv).

- All models beat the random baseline (PR-AUC 0.53 to 0.55 against 0.42), and their confidence intervals overlap, so no single model is clearly best.
- Class weights and SMOTE raised recall for severe breaches from about 0.55 to 0.63 up to 0.86 to 0.93, with lower precision.
- A tuned threshold gave plain logistic regression the same balance (recall 0.95, precision 0.47). Imbalance handling mainly moved the threshold; it did not rank breaches more accurately.
- With the stricter 50,000 cutoff, models without imbalance handling caught almost no severe breaches (recall 0 to 3%), while class weights and SMOTE reached 74 to 93% recall at a precision of 0.25 to 0.27.
- Hacking/IT incidents and network-server breaches were the strongest predictors of severity; paper or film breaches were linked to lower severity.

![SHAP summary](results/shap_summary.png)

## Repository contents

| File | What it is |
|---|---|
| `HHS_Breach_Severity_Pilot.ipynb` | Full analysis, with outputs |
| `results/results_table.csv` | Test-set performance for all nine models |
| `results/bootstrap_ci.csv` | Bootstrap 95% confidence intervals for PR-AUC |
| `results/threshold_tuning.csv` | Results with thresholds tuned on 2019 to 2021 |
| `results/sensitivity_50k.csv` | Results with severe defined as more than 50,000 affected |
| `results/top_predictors.csv` | Mean absolute SHAP values, top 10 features |
| `results/shap_summary.png` | SHAP summary plot |

## How to run

1. Install Python 3 and the packages in `requirements.txt` (`pip install -r requirements.txt`).
2. Download the HHS data as described in `data/README.md`.
3. Open `HHS_Breach_Severity_Pilot.ipynb` and run all cells. The notebook writes the result files and the SHAP figure.

Results may differ slightly from those shown if HHS has updated the portal since the data was retrieved (November 9, 2026).

## Limitations

HHS records cover reported breaches affecting at least 500 individuals. They do not measure employee behavior, internal security practices or unreported incidents. The findings describe patterns among reported breaches; they do not show causation or predict the risk for a single organization.

## Related project

[hospital-breach-resources](https://github.com/kutub-uddin-apu/hospital-breach-resources) links the same HHS breach reports to CMS, AHRQ and USDA hospital data to study whether hospitals with fewer resources (small, rural or financially weaker hospitals) face different breaches.
