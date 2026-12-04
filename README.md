# What Drives Late Deliveries? A Statistical Analysis of E-Commerce Logistics

Statistical analysis of **95,082 delivered orders** from Olist, a Brazilian
e-commerce marketplace (2016–2018). The project asks how long deliveries take,
where and when they run late, and how lateness relates to customer reviews.

**Tools:** Python · SQL (SQLite) · pandas · NumPy · Matplotlib · SciPy ·
empiricaldist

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
   but the North-East gets about the same buffer as the South-East (13 vs 12 days) despite much more
   variable deliveries.

4. **Delivery time is lognormal, not normal.** The median order arrives in
   10 days and 70.9% within two weeks, but 4.5% take more than a month. A normal
   model predicts impossible negative delivery times for 9.5% of orders; a
   lognormal model matches the data within about 2 percentage points.

5. **Lateness comes in bursts.** The monthly late rate stays around 3% for most
   of 2017, then jumps to 12.4% in November 2017 (Black Friday) and to 14–19% in
   February–March 2018.

<!-- Add the key charts here, e.g.:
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
| Q5 | Which factors predict delay? | *Planned* | `05_regression` |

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
reviews the latest review was kept.

---

## Notebooks

| Notebook | Content |
|---|---|
| [`01_load_and_clean`](notebooks/01_load_and_clean.ipynb) | Load 9 CSVs into SQLite; data-quality checks; SQL joins to one row per order; feature engineering (`delivery_days`, `delay_days`, `is_late`, `same_state`, …); save the `analysis` table |
| [`02_eda`](notebooks/02_eda.ipynb) | Summary statistics, distributions, monthly trends, breakdowns by state, same-state shipping and review score |
| [`03_distributions_bootstrap`](notebooks/03_distributions_bootstrap.ipynb) | PMF/CDF of delivery time; normal vs lognormal models (CDF, Q-Q plots); regional CDFs; bootstrap 95% CIs for medians, means, gaps and late rates |
| [`04_hypothesis_tests`](notebooks/04_hypothesis_tests.ipynb) | H1–H3: permutation tests, Welch's t-test, Mann-Whitney U, one-sample t-test, effect sizes, Bonferroni check |
| `05_regression` | *Planned:* linear and logistic regression for Q5 |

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

## Limitations

- **Observational data:** results show associations, not causes. Late orders
  differ from on-time orders in region, month and product.
- **Confounding example:** same-state orders looked twice as reliable as
  cross-state orders nationally, but among São Paulo customers the late-rate
  difference disappeared (4.8% vs 4.1%), because 89% of same-state orders are
  SP → SP.
- **Right-censoring:** orders still in transit at the data cut-off are
  excluded, so the slowest deliveries, and possibly the regional gaps, are
  understated.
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

Code: MIT. Data: Olist, via Kaggle, CC BY-NC-SA 4.0 (not redistributed here).