# Proactive Revenue Guard & Smart Right-Sizing
**Predictive Early-Warning System for Silent Revenue Contraction in Telecommunications**

> **Executive Impact (Base Case):** **+\$2,039,362 USD** projected net annual profit | **566.5% ROI** | **\$6.66** preserved per **\$1.00** spent

---

## 1. Business Problem & Financial Rationale
In saturated telecom markets, customer acquisition costs significantly exceed retention costs. Rather than waiting for total account cancellation (*churn*), this project targets an earlier, high-value blind spot: **silent revenue contraction** (customers experiencing a monthly revenue drop of at least **11.27%**).

Using historical billing, usage, and credit records across **100,000 customers**, this proof-of-concept identifies at-risk accounts early and pairs predictions with a **Proactive "Smart Right-Sizing"** intervention—migrating vulnerable users to higher fixed-allowance plans and providing targeted technical relief to eliminate unexpected overage charges (*Bill Shock*).

---

## 2. Financial Impact & Sensitivity Analysis
Each captured at-risk customer represents an average monthly loss of **\$59.05 USD** (**\$708.65 USD annualized**). By restricting outreach to the **Top 20% highest-risk segment** (**20,000 customers** at **\$18.00/contact**), the total campaign budget is capped at **\$360,000 USD**.

| Scenario | Success Rate | Stabilized Customers | Campaign Cost | Gross Revenue Saved | **Net Annual Profit** | **ROI** | Capital Efficiency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Conservative** | 15% | 2,031 | \$360,000 | \$1,439,617 | **+\$1,079,617** | **299.9%** | \$4.00 : \$1.00 |
| **Base Case (Selected)** | **25%** | **3,385** | **\$360,000** | **\$2,399,362** | **+\$2,039,362** | **566.5%** | **\$6.66 : \$1.00** |
| **Optimistic** | 35% | 4,740 | \$360,000 | \$3,359,107 | **+\$2,999,107** | **833.1%** | \$9.33 : \$1.00 |

* **Why 25% Base Case?** Reflects industry benchmarks for proactive *in-base* plan optimization while conservatively assuming 75% of contacted accounts do not stabilize. Even at a 15% acceptance rate, the initiative yields nearly **3x ROI**.
* **Validation & Governance:** A 3-month **A/B pilot** (2,000 flagged accounts split evenly into control and treatment groups) is designed to validate incremental causal lift and monitor potential ARPU cannibalization before full deployment.

---

## 3. Analytical & Modeling Highlights

### Root-Cause Discovery & Leakage Prevention
* **Non-Linear Driver Detection:** Linear correlation (Pearson `+0.017`) masked the effect of overage charges (`ovrrev_Mean`), whereas Spearman rank correlation exposed a strong inverse relationship (`-0.126`).
* **Strict Data-Leakage Control:** Contemporaneous 3-month window variables (`change_mou`, `avg3rev`, `avg3mou`, `avg3qty`) and post-event `churn` were excluded to ensure production validity.
* **Custom Financial & Friction Features:** Engineered contractual-fit ratios (`fixed_rev_share`, `ovr_share_rev`, `ovr_to_mrc_ratio`) and service-friction indicators (`support_mou_share`).

### Model Benchmarking (70/30 Stratified Split — 80/20 Imbalance)
| Model | Accuracy | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: |
| Logistic Regression (Balanced) | 79.22% | 0.8563 | — |
| Random Forest Classifier | 81.23% | 0.8876 | — |
| **XGBoost Classifier (Selected)** | **84.43%** | **0.9272** | **0.7120** |

* **Operational Targeting (Lift):** On the 30,000-customer test set, XGBoost achieves **90.71% Recall** (5,393 of 5,945 declining accounts) and a **3.42x Lift** in the Top 20% risk decile—capturing **68.34% of all severe revenue losses** (4,063 accounts).
* **Key Drivers (Gain):** `ovrrev_Mean` dominates feature importance (`2,752.38`), followed by `avg6rev`, `ovrmou_Mean`, and engineered feature `fixed_rev_share` (`#4`, `145.79`).

![Confusion Matrix and Precision-Recall Curve](assets/pr_curve_confusion_matrix.png)
![Feature Importance](assets/feature_importance_gain.png)

---

## 4. Repository Structure & Data Confidentiality
```text
├── notebooks/
│   └── proactive_revenue_guard.ipynb   # Full reproducible workflow with executed outputs
├── reports/
│   └── Proactive_Revenue_Guard_Presentation.pdf
├── assets/                             # Saved evaluation & EDA charts
├── requirements.txt                    # Python dependencies
└── README.md
```

> **Data Confidentiality Notice:** Due to the data provider's privacy policies, raw customer datasets (`Client.csv`, `Record.csv`) are not included in this repository. All notebook cells retain their executed outputs, tables, and visualizations for inspection.

---

## 5. References
* **McKinsey & Company:** *Reducing churn in telecom through advanced analytics*
* **AGS Advising:** *CAC vs Retention Cost: The 5–25× Budget Mistake*
* **GSMA Intelligence:** *Mobile churn trends and customer retention strategies*
* **Counterpoint Research:** *Smartphone Replacement Cycle Forecast, 2016–2029*
