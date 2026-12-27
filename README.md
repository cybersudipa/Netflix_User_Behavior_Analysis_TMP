# Netflix User Watching Behavior Analysis

**Repository name:** `Netflix_User_Behavior_Analysis_TMP`  
**Institution:** Government College of Engineering and Ceramic Technology  
**Submitted By:** Sudipa Mondal — GCECTB-L26-2007-(Team Cyber Hunters) <br>
**Department:** Computer Science and Engineering <br>
**Mentor:** Arijit Midya  

## Project overview
This project performs a full exploratory data analysis of the supplied Netflix-style user watching behaviour dataset. The work includes data understanding and quality checks, univariate analysis, bivariate association testing, multivariate profiling, tenure cohort analysis, statistical hypothesis testing, a simple holdout churn-model diagnostic, and practical recommendations.

**Dataset scope:** The supplied CSV contains 50,000 rows and 20 columns. Its assignment description states that it simulates realistic user behaviour on a streaming platform. It is not official Netflix customer telemetry. All numeric findings in the notebook and presentation are derived from the included CSV; no external market or business data was added.

## Problem statement
Can the supplied demographic, subscription, device, viewing, recommendation and recency fields explain or segment platform churn? The analysis tests this question using descriptive statistics, group comparisons, association tests, correlations and a basic logistic-regression holdout diagnostic.

## Main findings
- **50,000 user records** and 20 columns; all `user_id` values are unique.
- **No missing cells**, no exact duplicate rows and no duplicate identifiers were found.
- **9,964 users are labelled churned**, giving an observed churn rate of **19.93%** (95% Wilson interval: 19.58%–20.28%).
- Standard is the largest subscription tier (19,931 users; 39.86%). Churn rates are close across Basic (19.24%), Standard (20.09%) and Premium (20.39%). The plan association has a very small effect size and does not remain significant after FDR correction.
- The `monthly_fee` field has three values (7.99, 12.99 and 15.99) distributed almost identically across all plan labels. The plan × fee chi-square test has p ≈ 0.922. Do not interpret monthly-fee sums as verified revenue or MRR.
- Average daily watch time is 154.95 minutes; mean binge sessions are 7.00 per month; mean completion rate is 64.53%.
- 49.59% of users have not logged in for 30+ days, and 24.94% for 45+ days. The 45-day cut is an analyst-defined dormancy proxy, not a source-provided definition—and it does not separate churn in this sample.
- The largest absolute Spearman correlation among numeric fields is approximately 0.013, indicating near-zero pairwise relationships in this simulated snapshot.
- A stratified 80/20 logistic regression obtains holdout ROC-AUC **0.492**, average precision **0.192** versus churn prevalence **0.199**, and balanced accuracy **0.500**. This is not a useful churn model.

## Business conclusion
The strongest defensible recommendation is **not** a price or targeting change. Improve source instrumentation and definitions first: capture event timestamps, billing/cancellation status, session-level playback, recommendation impressions/clicks, and a reliable plan-price catalogue. Re-run lifecycle analysis and retention experiments only after the data supports them.

## Repository contents
```text
Netflix_User_Behavior_Analysis_TMP/
├── data/
│   └── netflix_user_behavior_dataset.csv
├── notebooks/
│   └── netflix_user_behavior_eda.ipynb
|--Presentation: Netflix_User_Behavior_Analysis_Cyber_Hunters.pdf
├── outputs/
│   ├── analysis_summary.json
│   ├── charts/                 # exported figures used in the deck
│   └── tables/                 # reproducible derived result tables
├── README.md
├── requirements.txt
└── .gitignore
```

## Run the notebook
1. Clone this repository.
2. Create and activate a Python environment.
3. Install dependencies: `pip install -r requirements.txt`.
4. Open `notebooks/netflix_user_behavior_eda.ipynb` in Jupyter.
5. Run all cells. The notebook reads the CSV from `data/`, recomputes the analysis and exports derived summary tables to `outputs/tables/`. Figures render inline; the pre-exported chart PNGs in `outputs/charts/` are included for the presentation.

## Methods
- Descriptive statistics, frequency tables and distributions.
- Wilson 95% confidence interval for the churn proportion.
- Chi-square tests and Cramér's V for categorical associations.
- Mann–Whitney U tests for numeric group comparisons.
- Spearman rank correlations for monotonic relationships.
- Benjamini–Hochberg false-discovery-rate adjustment across exploratory tests.
- Logistic-regression diagnostic with standardised numeric fields, one-hot categorical fields and a stratified 80/20 holdout split (random state 42).

## Important limitations
- The dataset is simulated and cross-sectional.
- `churned` is a binary field without a documented operational definition or event timestamp.
- There are no event-level histories, billing details, currency definition, discount data or title-level viewing metadata.
- Tenure groups are cross-sectional comparisons, not longitudinal cohorts followed over time.
- A 45-day last-login threshold is an analyst-defined proxy only.
- Correlation and statistical association are not causation.

## Reproducibility note
All reported values and visuals were computed from `data/netflix_user_behavior_dataset.csv`. The supplied reference presentation informed the narrative structure (dataset audit → univariate → bivariate → multivariate → cohort → recommendations), not the findings or numbers.
