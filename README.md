# The-Look E-Commerce Analytics — End-to-End Portfolio

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard%20%26%20DAX-F2C811?logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Data%20Cleaning%20%26%20Feature%20Engineering-3776AB?logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI--Assisted-UI%20%26%20Dashboard%20Design-6E56CF)

- **Notebook:** [notebooks/data_cleaning_and_analysis.ipynb](notebooks/data_cleaning_and_analysis.ipynb)
- ## Power BI Dashboard

The interactive Power BI dashboard is available on Google Drive.

📥 **[Download Power BI Dashboard Files](https://drive.google.com/drive/folders/1mveQh-7Z8iNaFAwCDA7DcLF652XpsJag?usp=drive_link)**

> Download the PBIX file and open it using Power BI Desktop.

---

## Business Questions & Answers

| Business Question | Answer | Supporting Artifact |
| :--- | :--- | :--- |
| **What drives incomplete orders (canceled & returned items)?** | Cancellations (\$1,602,475 loss): 100% occurred pre-shipment (Unshipped) on low-priced items, pointing directly to inventory stockouts and warehouse fulfillment delays.<br>Returns (\$1,097,307 loss, 28.6% return rate): Items are returned within just 1.5 days of delivery across varying price points, indicating product quality, sizing, or description mismatch issues (led by Outerwear & Coats and Jeans). | `data/processed/fact_incomplete_items` & [EDA For Incomplete Orders](docs/EDA%20For%20Incomplete%20Orders.png) |
| **How well do customers retain after their first purchase?** | Retention drops sharply immediately after the first order, with an average Month 1 retention rate of only 3.4% (and 88.1% of customers being one-time buyers). However, retention spiked to 6.18% in Q4 2023 during peak seasonal promotions, and customers who reach Month 3 stabilize into long-term repeat buyers (~1%–1.5% monthly). | `data/processed/fact_cohort` & [Cohort Retention Analysis](docs/Cohort%20Retention%20Analysis.png) |
| **Who are the highest-value (VIP) vs. at-risk customers?** | At Risk (6,389 customers): Represent the largest revenue pool at \$631,140, making targeted win-back campaigns the highest-ROI opportunity.<br>Champions (\$590K revenue): High-frequency, recent buyers who should be retained via VIP loyalty perks and early access rather than margin-cutting discounts. | `data/processed/dim_rfm` & [RFM Customer Segmentation](docs/RFM%20Customer%20Segmentation.png) |
| **Which products or categories are frequently bought together?** | The strongest affinity pair is Suits & Sport Coats ➡️ Socks (Lift = 1.96), followed by Leggings ➡️ Intimates, providing clear opportunities for checkout cross-selling and pre-packaged outfit bundles to lift Average Order Value (AOV). | `data/processed/mba_rules` & [Market Basket Analysis](docs/Market%20Basket%20Analysis.png) |
| **What is the overall health of the business at a glance?** | While customer acquisition is strong, post-purchase leakage is the primary bottleneck: \$2.7M in combined lost revenue from cancellations/returns and a 96.6% drop-off after Month 1. Fixing inventory sync, improving size guides, and launching a Month-1 second-order coupon are the top growth levers. | [Executive Summary](docs/executive%20summary.png) |

---

## Tools & Tech Stack

| Layer | Tool | Role in This Project |
| :--- | :--- | :--- |
| **Data Cleaning & Feature Engineering** | **Python** (`Jupyter Notebook`) | Cleaned raw CSV tables, handled missing/invalid values, separated incomplete items (`Canceled` / `Returned`), and generated analytical tables (`dim_rfm`, `fact_cohort`, `mba_rules`, `fact_incomplete_items`). |
| **Data Modeling & Analytics** | **Power BI** (`DAX` & `Star Schema`) | Designed a clean relational model separating dimension and fact tables, built centralized DAX measures, and enforced accurate filtering for KPI integrity. |
| **Dashboard Design & UI** | **AI-Assisted Dashboarding** | Accelerated visual layout structure, hierarchy, and clean styling across report pages. |

---

## Project Workflow (End-to-End Pipeline)

```text
[1. Raw Layer]  data/raw/ (4 tables: orders, order_items, products, users)
       │
       ▼
[2. Python ETL]  notebooks/data_cleaning_and_analysis
       ├── Data cleaning, type casting, null & duplicate checks
       ├── Splitting completed vs. incomplete order items
       └── Feature engineering: RFM, Cohort Retention & Market Basket Analysis
       │
       ▼
[3. Processed]   data/processed/ (8 modeling-ready tables)
       │   ├── Dimensions: dim_orders, dim_products, dim_users, dim_rfm
       │   └── Facts & Rules: fact_order_items, fact_incomplete_items, fact_cohort, mba_rules
       ▼
[4. Power BI]    powerbi/ecommerce_dashboard
       ├── Star-style Data Modeling (Dimensions ↔ Facts)
       ├── DAX Measures & KPI Logic
       └── AI-Assisted Dashboard Layout & Visual Polish
       │
       ▼
[5. Docs & QA]   docs/ (Dashboard previews & Data Model documentation)
```

---

## Dashboard Pages & Roles

| Executive Summary | Data Model |
| :---: | :---: |
| ![Executive Summary](docs/executive%20summary.png) | ![Data Model](docs/data_model.png) |
| High-level KPIs and entry point for stakeholders. | Reference view of dimension/fact tables and relationships. |

| EDA For Incomplete Orders | Cohort Retention Analysis |
| :---: | :---: |
| ![EDA For Incomplete Orders](docs/EDA%20For%20Incomplete%20Orders.png) | ![Cohort Retention Analysis](docs/Cohort%20Retention%20Analysis.png) |
| Diagnoses canceled & returned items and leakage areas. | Tracks repeat-purchase retention and churn curves by cohort. |

| RFM Customer Segmentation | Market Basket Analysis |
| :---: | :---: |
| ![RFM Customer Segmentation](docs/RFM%20Customer%20Segmentation.png) | ![Market Basket Analysis](docs/Market%20Basket%20Analysis.png) |
| Groups VIP, loyal, and at-risk customers for CRM actions. | Surfaces co-purchased products/categories and association rules. |

---

## Next Steps

Pair MBA rules and RFM segments with controlled A/B tests and upstream data-quality checks before automating production refreshes.
