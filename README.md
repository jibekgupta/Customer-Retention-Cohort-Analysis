# Customer Retention Analysis Using Cohort Methodology

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0+-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7+-11557c?style=flat&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12+-3696b9?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

---

## Executive Summary

A digital wallet platform wanted to understand **how customers behave after their first transaction** and whether incentives drive repeat usage. I used Python (pandas, NumPy, matplotlib, seaborn) in a Jupyter notebook to clean transaction data, build cohorts by first-purchase month, compute retention rates, and visualize retention heatmaps and drop-off curves — delivering actionable insights on retention patterns and incentive effectiveness.

> **Core question:** How can cohort analysis uncover retention patterns, identify drop-off points, and evaluate whether cashback and loyalty points improve customer retention?

---

## Key Results at a Glance

| Metric | Value |
|---|---|
| Transactions analyzed | 5,000 (4,755 successful) |
| Cohorts defined | 8 (Aug 2023 – Aug 2024) |
| Unique users (month 1) | ~2,500+ |
| Retention focus | Monthly return rate by cohort |
| Cashback vs no cashback | Retention comparison by segment |
| Loyalty points impact | High vs low loyalty retention curves |

---

## Project Workflow

```
Raw Dataset (CSV, 5,000 rows × 16 cols)
        │
        ▼
┌─────────────────────────┐
│  Python (Pandas/NumPy)  │  → Load, clean, filter successful transactions
│  Jupyter Notebook       │  → Convert dates, validate types, check duplicates
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│  Feature Engineering    │  → transaction_month, first_purchase_date
│  Cohort Construction    │  → cohort_month, cohort_index
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│  Retention Analysis     │  → Cohort table, retention rate matrix
│  Visualization          │  → Heatmaps, drop-off curves, incentive comparison
└─────────────────────────┘
        │
        ▼
 Business Insights + Recommendations
```

---

## Dataset Overview

- **Source:** Digital wallet transaction dataset (simulated real-world data)
- **Records:** 5,000 transactions across 16 attributes (4,755 successful after filtering)
- **Dimensions:** Transaction details, product, merchant, payment method, device, location, incentives

| Column | Description |
|---|---|
| `user_id` | Unique customer identifier |
| `transaction_date` | Date and time of transaction |
| `transaction_status` | Successful / Failed / Pending |
| `product_amount` | Transaction value |
| `product_category`, `product_name` | Product details |
| `merchant_name`, `merchant_id` | Merchant information |
| `transaction_fee`, `cashback`, `loyalty_points` | Fees and incentives |
| `payment_method` | Card, UPI, Wallet, etc. |
| `device_type` | iOS / Android |
| `location` | Urban / Suburban / Rural |

**Data quality:** Filtered to successful transactions only. No missing values in key fields. Duplicate transaction IDs checked.

---

## 1. Data Preparation & Transformation (Python)

**Notebook:** `customer-retention-using-cohort-analysis.ipynb`

Steps performed:
- Loaded `digital_wallet_transactions.csv` from the project root
- Converted `transaction_date` to datetime
- Ensured numeric columns (`transaction_fee`, `cashback`, `loyalty_points`) and ID columns (`user_id`, `merchant_id`) as appropriate types
- Filtered to successful transactions only (4,755 rows)
- Verified no duplicate `transaction_id` values

---

## 2. Cohort Construction & Retention Analysis

**Notebook:** `customer-retention-using-cohort-analysis.ipynb`

- Created `transaction_month` (year-month from transaction date)
- Computed `first_purchase_date` per user (earliest transaction)
- Defined `cohort_month` (month of first purchase) and `cohort_index` (months since first purchase)
- Built cohort table: unique active users per cohort and cohort index
- Computed retention rate (%) = (active users in month N / cohort size in month 1) × 100

---

## 3. Visualization

**Notebook:** `customer-retention-using-cohort-analysis.ipynb`

- **Retention heatmap:** Cohort month (rows) × cohort index (columns), color-coded retention %
- **Average drop-off curve:** Mean retention across cohorts by month since first purchase
- **Revenue per cohort:** Total transaction value by cohort and month
- **ARPU heatmap:** Revenue per active user by cohort
- **Incentive impact:** Retention curves for cashback vs no cashback, high vs low loyalty points

---

## 4. Key Business Insights

1. **Retention declines over time** — Most cohorts show a steep drop from month 1 to month 2, with gradual decay thereafter; early engagement is critical.
2. **Cashback correlates with better retention** — Users who receive cashback tend to return more frequently in the first few months, suggesting early incentives reduce friction.
3. **Loyalty points support long-term engagement** — Users with higher loyalty points show slower retention decay, indicating habit formation and program effectiveness.
4. **Cohort performance varies** — Some cohorts retain users better over time, suggesting improvements in product experience or acquisition quality across periods.
5. **Revenue concentration in month 1** — First-month revenue dominates; strategies to extend revenue into later months can improve LTV.

---

## 5. Business Recommendations

| Priority | Recommendation | Rationale |
|---|---|---|
| High | Increase early-stage cashback incentives | Reduce first- and second-month churn; cashback users show better retention |
| High | Promote loyalty rewards immediately after first purchase | Encourage repeat usage and habit formation |
| Medium | Improve mobile user experience | Address faster churn among mobile users if observed |
| Medium | Target high-retention cohorts with premium offers | Personalize campaigns for engaged segments |
| Low | Extend revenue beyond month 1 | Focus on retention to improve lifetime value |

---

## Repository Structure

```
customer-retention-using-cohort-analysis/
│
├── customer-retention-using-cohort-analysis.ipynb   # Python: data cleaning, cohort analysis, visualization
├── digital_wallet_transactions.csv                  # Raw dataset (5,000 rows)
├── requirements.txt                                # Python dependencies
├── LICENSE                                         # MIT License
└── README.md                                       # This file
```

---

## Reproducibility

**Python environment:**
```bash
pip install -r requirements.txt
```

**Run the notebook:**
```bash
# From the project root (so digital_wallet_transactions.csv is found)
jupyter notebook customer-retention-using-cohort-analysis.ipynb
```

Then run all cells (Cell → Run All).

---

## Skills Demonstrated

`Cohort Analysis` · `Retention Metrics` · `Data Cleaning` · `Feature Engineering` · `Pandas` · `Data Visualization` · `Heatmaps` · `Business Intelligence` · `Data Storytelling`

---

*Analysis by Jibek Gupta · [jibekgupta059@gmail.com](mailto:jibekgupta059@gmail.com)*
