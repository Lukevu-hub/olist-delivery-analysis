# What Drives Late Deliveries? A Statistical Analysis of E-Commerce Logistics

Statistical analysis of **95,082 delivered orders** from Olist, a Brazilian
e-commerce marketplace (2016–2018). The project asks how long deliveries take,
where and when they run late, how lateness relates to customer reviews, and
which factors predict delay.

**Tools:** 
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## Key findings

1. **Late deliveries are strongly linked to bad reviews.** Late orders score
   2.02 points lower on average (95% CI: 1.98 to 2.06; permutation test
   p < 0.0001; Cohen's d = 1.71, a very large effect). 53.8% of late orders
   receive a 1-star review, versus 6.6% of on-time orders. Late orders are only
   6.7% of reviewed orders but account for about 37% of all 1-star reviews.

2. **Customers in the North wait 11 days longer than in the South-East**
   (median 20 vs 9 days; 95% bootstrap CI for the gap: 10–12 days). For the
   slowest 10% of orders the gap grows to 16 days (36 vs 20 days).

3. **The estimated delivery date is padded but badly targeted.** Orders arrive
   11.8 days before the estimated date on average (95% CI: −11.89 to −11.76;
   p < 0.0001; d = −1.16), yet 6.85% are still late. The North-East has the
   highest late rate, 12.8% (95% CI: 12.1–13.5%), about twice the South-East's
   6.2%, while the slower North has 8.6%: the North receives a 17-day buffer,
   but the North-East gets about the same buffer as the South-East (13 vs 12
   days) despite much more variable deliveries.

4. **Delivery time is lognormal, not normal.** The median order arrives in
   10 days and 70.9% within two weeks, but 4.5% take more than a month. A normal
   model predicts impossible negative delivery times for 9.5% of orders; a
   lognormal model matches the data within about 2 percentage points.

5. **Lateness comes in bursts.** The monthly late rate stays around 3% for most
   of 2017, then jumps to 12.4% in November 2017 (Black Friday) and to 14–19% in
   February–March 2018. Holding other factors constant, orders placed in March
   2018 had about 8 times the odds of being late of orders placed in January
   2017 (OR 8.1, 95% CI: 5.3–12.5), while delivery time rose only about 20%.

6. **Distance drives delivery time; slow and late are different problems.**
   Holding region, month, freight, weight and order size constant, shipping
   within the same state shortens delivery time by 40% (95% CI: 39.8–40.8%)
   and lowers the odds of being late by 42% (odds ratio 0.58). The North is the
   slowest region (+58% delivery time vs the South-East) but is not more often
   late (OR 1.14, CI includes 1), while the North-East is both slower (+44%) and
   more often late (OR 1.82).

<!-- Key charts:
![Review scores: late vs on-time orders](figures/review_scores_late_vs_ontime.png)
![Delivery time by region](figures/delivery_time_by_region_cdf.png)
-->

---

## Business questions

| # | Question | Answer (short) | Notebook |
|---|---|---|---|
| Q1 | How are delivery times distributed? | Lognormal, not normal: median 10 days, 70.9% within two weeks, 4.5% take more than a month | `03_distributions_bootstrap` |
| Q2 | How large is the delivery gap between regions? | North waits 11 days longer than South-East at the median (95% CI 10–12 days); North-East 8 days (CI 8–9) | `03_distributions_bootstrap`, `04_hypothesis_tests` |
| Q3 | Do late orders receive lower review scores? | Yes: 2.02 points lower (95% CI 1.98–2.06, p < 0.0001, d = 1.71) | `02_eda`, `04_hypothesis_tests` |
| Q4 | Is the estimated delivery date well calibrated? | No: orders arrive 11.8 days early on average (p < 0.0001), yet 6.85% are late, and the North-East's late rate (12.8%) is twice the South-East's | `02_eda`, `03_distributions_bootstrap`, `04_hypothesis_tests` |
| Q5 | Which factors predict delay? | Same-state shipping (−40% delivery time, OR 0.58 for lateness) and customer region drive delivery time; purchase month drives lateness most (up to 8× the odds); freight and weight matter little | `05_regression` |

---

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
(Kaggle, CC BY-NC-SA 4.0): about 100,000 orders across 9 related tables
(orders, items, customers, sellers, products, reviews, payments, geolocation).
The data is **not included in this repository**; see *How to reproduce*.

### Cleaning summary

| Step | Orders | Dropped |
|---|---|---|
| All orders | 99,441 | |
| Status = delivered | 96,478 | 2,963 |
| All timestamps present | 96,455 | 23 |
| Stages in chronological order | 95,082 | 1,373 |

The final table has **one row per order** (95,082 rows, 95.6% of all orders).
Item-level data was aggregated per order, and for the 547 orders with several
reviews the latest review was kept. The regression models use 93,576 of these
orders (98.4%), excluding multi-seller orders, orders without a valid product
weight, and 2016 orders.

---

## Notebooks

| Notebook | Content |
|---|---|
| [`01_load_and_clean`](notebooks/01_load_and_clean.ipynb) | Load 9 CSVs into SQLite; data-quality checks; SQL joins to one row per order; feature engineering (`delivery_days`, `delay_days`, `is_late`, `same_state`, …); save the `analysis` table |
| [`02_eda`](notebooks/02_eda.ipynb) | Summary statistics, distributions, monthly trends, breakdowns by state, same-state shipping and review score |
| [`03_distributions_bootstrap`](notebooks/03_distributions_bootstrap.ipynb) | PMF/CDF of delivery time; normal vs lognormal models (CDF, Q-Q plots); regional CDFs; bootstrap 95% CIs for medians, means, gaps and late rates |
| [`04_hypothesis_tests`](notebooks/04_hypothesis_tests.ipynb) | H1–H3: permutation tests, Welch's t-test, Mann-Whitney U, one-sample t-test, effect sizes, Bonferroni check |
| [`05_regression`](notebooks/05_regression.ipynb) | Linear regression on log(delivery days) and logistic regression on lateness; percentage effects, odds ratios, residual check and example predictions |

---

## Methods

- **SQL (SQLite)** for joins and aggregation to order level, with a check at
  each step that the table has exactly one row per order.
- **Distribution fitting:** empirical CDFs compared with normal and lognormal
  models, plus Q-Q plots.
- **Bootstrap** (1,000 resamples) for 95% confidence intervals of medians,
  means, regional gaps and late rates, without assuming normality.
- **Hypothesis tests:** permutation tests (10,000 shuffles), with Welch's
  t-test and the Mann-Whitney U test as robustness checks and a one-sample
  t-test for the estimated-date bias. Every result reports an effect size
  (Cohen's d) and a confidence interval, and a Bonferroni correction is applied
  for the three tests.
- **Regression (statsmodels):** linear regression on log(delivery days) and
  logistic regression on lateness, with the same predictors: same-state
  shipping, customer region, log freight, log weight, number of items and
  purchase month. Effects are reported as percentage changes and odds ratios
  with 95% confidence intervals; residuals are checked for patterns.

---

## Hypothesis test results

| Hypothesis | Test | p-value | Effect size | 95% CI | Conclusion |
|---|---|---|---|---|---|
| H1: late orders get lower reviews | Permutation (10,000) | < 0.0001 | d = 1.71 | 1.98 to 2.06 points | Supported |
| H2: delivery time differs (North-East vs South-East) | Permutation / Welch / Mann-Whitney | < 0.0001 (all three) | NE slower in ~81% of pairs | 9.0 to 9.5 days | Supported |
| H3: the estimated date is biased | One-sample t-test | < 0.0001 | d = −1.16 | −11.89 to −11.76 days | Supported |

All conclusions survive a Bonferroni correction for three tests. With 95,082
orders every test is significant, so the effect sizes show that the
differences are also large in practice.

---

## Regression results

Each effect holds all other factors constant (93,576 orders).

| Factor | Effect on delivery time | Effect on odds of being late |
|---|---|---|
| Same-state shipping | −40% (95% CI: −41 to −40%) | OR 0.58 (0.54–0.62) |
| North (vs South-East) | +58% (+54 to +62%) | OR 1.14 (0.95–1.37), no clear effect |
| North-East (vs South-East) | +44% (+42 to +46%) | OR 1.82 (1.68–1.97) |
| Freight | +1.8% per 10% higher freight | not significant (p = 0.07) |
| Peak months (Feb–Mar 2018, vs Jan 2017) | +20–27% | 5–8× the odds |

Model fit: R² = 0.38 for the linear model (typical prediction error: a factor
of about 1.7); pseudo R² = 0.085 for the logistic model. The models explain
systematic differences between orders, not individual deliveries.

**Example:** for two otherwise identical single-item orders in March 2018, the
model predicts 8.5 days and a 13.8% chance of being late for an SP customer
buying from an SP seller, versus 20.4 days and 33.3% for a North-East customer
buying from a seller in another state.

---

## Recommendations

1. **Set estimated dates by region, season and variability.** The North-East
   has twice the South-East's late rate with a similar buffer, and peak months
   multiply the odds of lateness up to 8 times. Estimates that account for
   this could cut late orders without faster delivery.
2. **Sell from closer to the customer.** Same-state shipping is the strongest
   measurable factor (−40% delivery time). Recruiting regional sellers, or
   holding stock, in the North and North-East would shorten delivery most.
3. **Plan extra capacity around peaks** such as Black Friday, when the late
   rate quadrupled.

---

## Limitations

- **Observational data:** results show associations, not causes. Late orders
  differ from on-time orders in region, month and product.
- **Confounding example:** same-state orders looked twice as reliable as
  cross-state orders nationally, but among São Paulo customers the late-rate
  difference disappeared (4.8% vs 4.1%), because 89% of same-state orders are
  SP → SP. The regression's same-state effect on lateness may therefore vary
  by region; an interaction term would be needed to test this.
- **Missing factors:** carrier, warehouse and product-category handling are not
  in the data, which limits how much of the variation the models can explain.
- **Right-censoring:** orders still in transit at the data cut-off are
  excluded, so the slowest deliveries, and possibly the regional gaps, are
  understated; recent months may look faster than they were.
- **Survey timing:** customers whose order had not arrived by the estimated
  date were surveyed before delivery, which may lower scores for late orders.

---

## How to reproduce

```bash
git clone https://github.com/Lukevu-hub/olist-delivery-analysis.git
cd olist-delivery-analysis
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. Download the dataset from Kaggle and unzip the 9 CSV files into `data/`.
2. Run the notebooks in order (`01` builds `data/olist.db`; the others read it).

---

## License

Code: 
![License: MIT](https://img.shields.io/badge/License-MIT-green)
![Data: Olist](https://img.shields.io/badge/Data-Olist%20(Kaggle)-blue)