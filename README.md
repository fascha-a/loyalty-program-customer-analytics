# Loyalty Program & Customer Analytics

## Project Overview
This project evaluates loyalty program performance and customer behavior using transaction-level and engineered customer/order/product datasets.

The analysis focuses on whether the loyalty program drives incremental value after discounts and rewards, and how it affects customer retention, order value, and repurchase behavior.

## Key Business Questions
- Does the loyalty program generate positive incremental profit after accounting for discounts and rewards?
- How do loyalty customers differ from non-loyalty customers in order value and repeat behavior?
- What do retention and cohort patterns suggest about long-term customer value?

## Notable Findings from Analysis
- Revenue peaked in early 2025 and declined into Q4, with major pressure from lower average order value.
- Orders using loyalty points show substantially higher basket values than non-loyalty orders.
- Loyalty customers return faster, with stronger early repeat behavior.
- Most customers are one-time buyers, while some cohorts show stronger retention that may indicate campaign or seasonal effects.

## Repository Contents
- `Q1.ipynb`: Main business analysis and conclusions.
- `ae_eda.ipynb`: Exploratory analysis and supporting diagnostics.
- `tableEngineering.ipynb`: Data/table engineering logic.
- `transactionsCleaning.ipynb`: Data cleaning workflow.
- `AE Yaya Creations EFM & TCF.pdf`: Project report/output artifact.
- `LoyaltyIowa_2026-01-20-1445.csv`: Source dataset used in analysis.
- `customer_level_data.csv`, `order_level_data.csv`, `product_level_data.csv`: Engineered data layers.
- `efm_transactions_cleaned.csv`: Cleaned transactional dataset.

## Notes
Some very large raw/intermediate files are intentionally excluded from Git tracking due GitHub file-size limits, but remain in the local project folder.
