# Customer Retention & Churn Analysis

**Future Interns | Data Science & Analytics | Task 2**

A retention analysis of 7,043 telecom subscribers (phone and internet) to answer: **who is leaving, when, why, and what should the business do about it?**

![Dashboard](images/00_dashboard.png)

## Headline numbers

| Metric | Value |
|---|---|
| Customers | 7,043 |
| Churned customers | 1,869 (**26.5%**) |
| Monthly revenue lost to churn | **$139K** (30.5% of monthly recurring revenue) |
| Avg monthly bill: churned vs retained | $74.44 vs $61.27 |
| Median tenure: churned vs retained | 10 months vs 38 months |

Churned customers paid **more** than retained ones, so churn is hitting the higher-value accounts.

## Key insights

### Churn patterns
1. **Contract type is the biggest dividing line.** Month-to-month customers churn at **42.7%**, versus 11.3% on one-year and 2.8% on two-year contracts. Month-to-month customers are 55% of the base but **88.6% of all churners**.
2. **The first year is the danger zone.** 53.3% of customers in their first 6 months churn, falling to 9.5% after 4 years. **55.5% of all churners leave within 12 months.**
3. **Risk factors stack.** Month-to-month + fiber optic + electronic check isolates 1,307 customers who churned at **60.4%** and make up **42% of all churn**.

### Retention drivers
4. **Fiber optic is a problem product.** 41.9% churn versus 19.0% for DSL. Fiber is 44% of customers but **82% of lost revenue** ($114K).
5. **Electronic check payers churn at 45.3%**, versus 15 to 19% for other methods. Automatic payment: 16.0% churn; manual: 34.7%.
6. **Protection add-ons are linked to staying.** Churn is about 42% without Online Security or Tech Support and about 15% with them. Churn falls from **56.7% with no add-ons to 5.3% with all four**. Streaming add-ons show no such effect.
7. **Seniors, singles and customers without dependents churn about twice as often.** Gender makes no difference.
8. **Higher bills, higher churn:** 10.9% under $35 a month, about 34% above $85.

### Customer lifetime
9. Only **70%** of month-to-month customers are still active after 12 months and 59% after 24. Customers on 2-year contracts stay an average of 57 months versus 18 for month-to-month.

## Recommendations

| # | Action | Evidence |
|---|---|---|
| 1 | Move month-to-month customers to 1 or 2-year plans (discount, free add-on or price lock) | 42.7% vs 2.8% churn; 88.6% of churners. Each 10% of churned month-to-month customers saved is about $12K a month |
| 2 | Build a 90-day onboarding and early-life programme | 53.3% churn in months 1 to 6 |
| 3 | Investigate fiber optic quality, pricing and support | 82% of lost revenue is fiber |
| 4 | Encourage automatic payment with a small bill credit | 45.3% churn on electronic check |
| 5 | Bundle Online Security and Tech Support free for the first months | 49.0% churn with neither vs 9.0% with both (A/B test it) |
| 6 | Run a save campaign on the **518 active high-risk customers** (month-to-month + fiber + e-check, worth $45.7K a month) | This profile churned at 60.4% |
| 7 | Add senior-friendly support and loyalty options | Seniors churn at 41.7% vs 23.6% |
| 8 | Review pricing on $85+ plans | About 34% churn above $85 |

## More charts

| | |
|---|---|
| ![Contract](images/01_contract.png) | ![Tenure](images/02_tenure_cohorts.png) |
| ![Retention](images/03_retention_curve.png) | ![Add-ons](images/05_addons.png) |
| ![Heatmap](images/07_cohort_heatmap.png) | ![Drivers](images/08_driver_ranking.png) |

## Method

1. **Cleaning:** checked for nulls and duplicates; `TotalCharges` held 11 blank values, all for brand-new customers (tenure 0), so they were set to 0 rather than dropped. Added churn flag, AutoPay flag, tenure cohorts and bill bands.
2. **Analysis:** churn rate and lost revenue by contract, tenure cohort, internet service, payment method, add-on services, demographics and price; retention curves; tenure x contract cohort heatmap; driver ranking by churn-rate gap; high-risk segment and revenue at risk.
3. **Output:** charts in `images/`, a target list of high-risk active customers in `data/high_risk_active_customers.csv`.

## Limitations

- **No stated churn reason** in the data, so reasons are inferred from behaviour. An exit survey would confirm them.
- **Association, not causation.** Contract, add-ons and payment method move together with customer commitment. Test recommendations with A/B pilots.
- **No signup date.** Cohorts use tenure instead of signup month, and the data is one snapshot, so time trends cannot be measured.
- **Contract lock-in** keeps the 1 and 2-year retention curves flat early on; their risk appears at renewal.

## Repository structure

```
FUTURE_DS_02/
├── Customer_Churn_Analysis.ipynb          # full analysis (run top to bottom)
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── high_risk_active_customers.csv     # retention target list (518 customers)
├── images/                                # exported charts
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Customer_Churn_Analysis.ipynb
```

## Tools

Python (pandas, NumPy, Matplotlib), Jupyter Notebook.

## Dataset

[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) on Kaggle.
