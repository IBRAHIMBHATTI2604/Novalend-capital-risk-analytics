<p align="center">
  <h1 align="center">NovaLend Capital — Loan Portfolio Risk Analytics</h1>
  <p align="center">
    End-to-end fintech risk analysis on 1.3M loan records using Python & Power BI
  </p>
</p>

---

## Overall View

| | |
|:---|:---|
| **Industry** | Fintech / Peer-to-Peer Lending |
| **Dataset** | 1,347,681 real loan applications (LendingClub, 2014–2018) |
| **Problem** | Default rate spiked from 4.8% to 6.2%; needed to identify drivers and fix underwriting |
| **Solution** | Python EDA + feature engineering + custom risk score + interactive Power BI dashboard |
| **Key Win** | Identified that FICO < 600 + DTI > 40% = 60% default rate — a clear, actionable cutoff |
| **Deliverables** | Cleaned dataset, Jupyter notebook, Power BI `.pbix`, executive recommendations |
| **Status** | ✅ Complete |

---

## Business Problem

NovaLend Capital (fictional fintech) saw its loan default rate climb from **4.8% to 6.2%** over 24 months. Institutional investors began pulling out. The executive team needed to know:

1. Which borrower traits most strongly predict default?
2. Can we segment every applicant into clear risk tiers *before* approval?
3. What specific underwriting changes will reduce defaults without destroying loan volume?

---

## Tech Stack

| Layer | Tool |
|:---|:---|
| **Environment** | Google Colab |
| **Languages** | Python |
| **Libraries** | Pandas, NumPy, Matplotlib, Seaborn |
| **Dashboard** | Power BI Desktop |
| **DAX** | Custom measures for KPIs and filtering |

---


---

## What I Did

### 1. Data Cleaning (Python)
- Loaded 1.3M loan records and inspected schema, nulls, and duplicates
- Converted messy text fields (`emp_length`: "10+ years", "< 1 year", "NI") into clean numeric values
- Parsed dates and extracted `issue_year` / `issue_month`
- Dropped sparse text columns (`desc`, `title`) and handled missing values

### 2. Feature Engineering
Created 7 new features to improve risk segmentation:

| Feature | Description |
|:---|:---|
| `income_bracket` | Low (<$40K), Medium ($40K–$80K), High ($80K–$150K), Very High (>$150K) |
| `dti_risk` | Low (<20%), Medium (20–35%), High (35–50%), Very High (>50%) |
| `fico_bracket` | Poor (<600), Fair (600–650), Good (650–700), Very Good (700–750), Excellent (>750) |
| `loan_bracket` | Small (<$5K), Medium ($5K–$15K), Large ($15K–$25K), Very Large (>$25K) |
| `high_risk_flag` | Binary flag: 1 if DTI>40 OR FICO<600 OR income<$30K |
| `risk_score` | Weighted composite: `(100−FICO)×0.4 + DTI×1.5 + (loan/1000)×0.5 + low_income_penalty` |
| `risk_category` | Low Risk, Medium Risk, High Risk, Very High Risk |

### 3. Exploratory Data Analysis
- **Correlation heatmap:** FICO negatively correlated with default; DTI positively correlated
- **Segmentation:** Calculated default rates by FICO, DTI, purpose, state, home ownership, and employment length
- **Time-series:** Default rate peaked at **24% in 2016** before declining
- **Risk validation:** Custom risk score produced a clean monotonic ladder (Low Risk → Very High Risk)

### 4. Power BI Dashboard
Built an executive-facing dashboard with:
- **6 KPI cards:** Total Loans, Total Defaults, Default Rate, Loan Volume, Avg DTI, Avg FICO
- **Trend line:** Default rate over time (2014–2018)
- **Risk charts:** By FICO bracket, DTI risk, US state, and loan purpose
- **Matrix table:** Risk category performance breakdown
- **4 slicers:** Year, Housing, Purpose, Credit Tier

---

## Key Findings

| # | Insight | Recommendation |
|:---|:---|:---|
| 1 | FICO < 600 = very high default probability | Implement a **FICO floor of 600** |
| 2 | DTI > 40% correlates with 35%+ default rate | **Hard decline** for DTI above 40% |
| 3 | Poor FICO + High DTI combination = ~60% default | **Auto-reject** this segment |
| 4 | Default rate spiked to 24% in 2016 | Investigate the **2016 vintage** |
| 5 | Debt consolidation = 58% of total volume | Monitor **concentration risk** |
| 6 | Renters default more than homeowners | Weight **home ownership** in scoring |
| 7 | Custom risk score segments cleanly | Deploy **risk tiers** in production |
| 8 | AR, MS, AL show elevated state-level defaults | Consider **state-based pricing** |

---




---

## How to Use

### Run the Python Analysis
1. Open `python/01_data_analysis.ipynb` in **Google Colab** or **Jupyter Notebook**
2. Upload the source file: `LC_loans_granting_model_dataset.csv`
3. Run all cells sequentially

### Explore the Power BI Dashboard
1. Open `powerbi/NovaLend_Risk_Dashboard.pbix` in **Power BI Desktop**
2. Data is embedded — no setup required
3. Use the slicers on the left to filter by year, purpose, credit tier, or home ownership

### Watch the Walkthrough
- A screen-recorded walkthrough of the full Python analysis is available in `video/python_walkthrough.mp4`

---

## Data Source

**Dataset:** LC_loans_granting_model_dataset  
**Publisher:** Universidad Complutense de Madrid (Zenodo)  
**Records:** 1,347,681 loans  
**Features:** Application-stage only (no post-approval data such as interest rate or grade)  
**Link:** [https://zenodo.org/records/11295916](https://zenodo.org/records/11295916)

---



---

## Contact

**Data Analyst:** [Ibrahim Irfan]  
**LinkedIn:** [https://www.linkedin.com/in/ibrahim-irfan-2b2246308/]  
**Email:** [ibrahimirfan2604@gmail.com]  


---

*This project was built as a portfolio piece to demonstrate end-to-end data analytics capabilities — from raw data cleaning and feature engineering to executive dashboard delivery and strategic business recommendations.*
