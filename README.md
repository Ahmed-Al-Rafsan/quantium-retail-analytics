# Quantium Retail Analytics — Chip Category Strategic Review

> Category performance analysis and trial store uplift evaluation for a major FMCG retailer.
> Completed as part of the **Quantium Data Analytics Job Simulation** on Forage.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Quantium](https://img.shields.io/badge/Quantium-Forage_Simulation-0b5394)

---

## 📌 Project Summary

Quantium's category managers needed two questions answered:

1. **Who drives chip category sales, and what do they buy?**
2. **Did the new store layout trial actually move the needle?**

This repository contains the full analysis pipeline — data cleaning, feature engineering, customer segmentation, trial vs control store evaluation — along with the final strategic report delivered to stakeholders.

---

## 🎯 Key Findings

| # | Finding | Commercial Implication |
|---|---|---|
| 1 | **Older Families on a Budget** are the #1 revenue segment ($168k) and volume driver (45k units) | Shelf strategy and promotions should prioritise this demographic |
| 2 | **Mainstream Young Singles/Couples** ($157k) are the #2 segment — but with completely different product preferences | Dual-track merchandising needed, not one-size-fits-all |
| 3 | **Kettle, Smiths, Natural Chip Co** dominate; 175g is the highest-frequency pack size | Core portfolio focus points for supplier negotiations |
| 4 | Trial Store 77 showed a clear sales & customer uplift vs control | Layout change is effective — but only in stores matching Store 77's profile |
| 5 | Trial Stores 86 and 88 showed marginal / no impact | Do NOT roll out nationally; target rollout recommended |

**Final recommendation:** Selective rollout to stores demographically similar to Store 77 (high density of Budget Families), prioritising shelf space for 175g packs from top-three brands.

---

## 🗂️ Repository Structure

```
quantium-retail-analytics/
├── README.md
├── notebooks/
│   ├── Task1_Customer_Product_Insights.ipynb    # Data cleaning, segmentation, feature engineering
│   └── Task2_Trial_Store_Evaluation.ipynb       # Trial vs control uplift analysis
├── reports/
│   ├── Retail_Analytics_Report.pdf              # Full written report (Tasks 1 & 2)
│   └── Chip_Store_Layout_Report.pdf             # Executive deck for Task 2
└── data/
    └── README.md                                # Data source note (data files not redistributed)
```

---

## 🛠️ Methodology

### Task 1 — Customer & Product Insights
- Loaded transaction data (~260k rows) and customer behaviour data
- Fixed Excel serial date encoding (`origin='1899-12-30'`)
- Removed outlier rows (`PROD_QTY >= 200`)
- Feature-engineered `PACK_SIZE` (regex extraction) and `BRAND` (first-word parse)
- Merged on `LYLTY_CARD_NBR` to join transactions with customer demographics
- Segmented by `LIFESTAGE × PREMIUM_CUSTOMER` and ranked by total sales and quantity

### Task 2 — Trial Store Performance Evaluation
- Built monthly store-level metrics (sales, unique customers, transactions)
- Compared trial stores (77, 86, 88) against matched control stores (233, 155, 40)
- Visualised trial vs control trends for each pair
- Synthesised findings into a commercial recommendation

> **Methodology note for interview:** The control stores in this submission were selected using the simulation's recommended pairing. For a production-grade version, controls should be selected via Pearson correlation on pre-trial sales and customer counts, then scaled by magnitude distance — the standard Quantium methodology. This is the next iteration I'd ship.

---

## 🧰 Tech Stack

- **Python 3.10** — pandas, numpy, matplotlib
- **Jupyter Notebooks** — exploratory analysis and final deliverables
- **Google Colab** — execution environment

---

## 📜 Certification

This project was completed as part of the [Quantium Data Analytics Job Simulation](https://www.theforage.com/simulations/quantium/data-analytics-rqkb) hosted on Forage, April 2026.

---

## 👤 Author

**Ahmed Al Rafsan** — Data Analyst | MBIS (Data Analytics), AIH Melbourne

🔗 [LinkedIn](https://www.linkedin.com/in/ahmed-al-rafsan-/) · 💻 [GitHub](https://github.com/Ahmed-Al-Rafsan) · ▶️ [YouTube — Rafsan Data & AI Lab](https://www.youtube.com/@AhmedAlRafsan)


---

*This work is for portfolio and educational purposes only. No proprietary Quantium data is redistributed.*
