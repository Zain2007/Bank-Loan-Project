# Bank Loan Analysis Dashboard (SQL & Power BI)

An end-to-end banking analytics project analysing **data from 38,576 loan applications** in 2021 (**$435.76M** funded, **$473.07M** received). This project uses **Microsoft SQL Server** to validate business KPIs, and **Power BI (Power Query & DAX)** to clean, model, and visualize the data in a 3-page interactive executive dashboard.

## Business Problem

To manage lending growth and credit risk, the bank needed a single reporting solution to answer:

1. **Portfolio Performance:** How many loans are issued, how much capital is funded, and how much is being repaid (Overall, Month-to-Date, and Month-over-Month)?

2. **Risk & Profitability:** What is the average interest rate and borrower Debt-to-Income (DTI) ratio, and what share of loans are **Good** (`Fully Paid` / `Current`) vs. **Bad** (`Charged Off`)?

3. **Lending Trends & Borrower Profile:** Which months, US states, loan terms, employment lengths, loan purposes, and home-ownership segments drive lending volume?

## Dashboard Walkthrough 

Every page shares a top KPI banner tracking **Overall**, **MTD (Dec 2021)**, and **MoM %** metrics:

### 1. Summary — *Executive Health & Risk*
![Summary](https://raw.githubusercontent.com/Zain2007/Bank-Loan-Project/main/dashboard_images/summary.png)

* **5 Core KPI Cards:** Total Loan Applications, Total Funded Amount, Total Amount Received, Avg. Interest Rate, and Avg. DTI.

* **Good vs. Bad Loan Breakdown:** Donut charts and KPI cards comparing Good Loans (`Fully Paid` + `Current`) against Bad Loans (`Charged Off`).

* **Loan Status Grid:** Side-by-side comparison of `Fully Paid`, `Current`, and `Charged Off` across applications, funded/received amounts, MTD figures, interest rate, and DTI.

* **Slicers:** `Purpose`, `State`, `Grade`.

### 2. Overview — *Trends & Borrower Segmentation*
![Overview](https://raw.githubusercontent.com/Zain2007/Bank-Loan-Project/main/dashboard_images/overview.png)

Includes a dynamic **`Select Measure`** switcher to toggle all visuals between **Applications**, **Funded Amount**, and **Amount Received**:

* **Monthly Trend (Area Chart):** Tracks seasonality and growth across 2021.

* **Regional Analysis (US State Map):** Highlights geographic lending concentration.

* **Loan Term (Donut Chart):** Compares 36-month vs. 60-month loans.

* **Employment Length & Loan Purpose (Bar Charts):** Shows borrower stability and top borrowing reasons.

* **Home Ownership (Treemap):** Breaks down lending by `RENT`, `MORTGAGE`, and `OWN`.

* **Slicers:** `Good v Bad Loan`, `State`, `Grade`.

### 3. Details — *Loan-Level Audit Grid*
![Details](https://raw.githubusercontent.com/Zain2007/Bank-Loan-Project/main/dashboard_images/details.png)

* A searchable, filterable table displaying individual loan records (`Loan ID`, `Purpose`, `Home Ownership`, `Grade`, `Sub-Grade`, `Issue Date`, `Funded Amount`, `Interest Rate`, `Installment`, `Total Payment`).

* **Slicers:** `Good v Bad Loan`, `State`, `Grade`.

## Key Findings (2021 Dataset)

| KPI | Overall (2021) | MTD (Dec 2021) | PMTD (Nov 2021) | MoM Change | 
| ----- | ----- | ----- | ----- | ----- | 
| **Total Loan Applications** | 38,576 | 4,314 | 4,035 | +6.91% | 
| **Total Funded Amount** | $435,757,075 | $53,981,425 | $47,754,825 | +13.04% | 
| **Total Amount Received** | $473,070,933 | $58,074,380 | $50,132,030 | +15.84% | 
| **Avg. Interest Rate** | 12.05% | 12.36% | 11.94% | +3.52% | 
| **Avg. DTI** | 13.33% | 13.67% | 13.30% | +2.78% | 

* **Strong Portfolio Quality:** **86.18%** (33,243) of loans are Good Loans ($370.22M funded / $435.79M received), while **13.82%** (5,333) are Charged Off ($65.53M funded / $37.28M received).

* **Top Loan Purpose:** **Debt Consolidation** leads with **47.2%** (18,214) of all applications, followed by **Credit Card** (4,998).

* **Preferred Term:** **73.2%** of borrowers choose **36-month** terms vs. **26.8%** for **60-month** terms.

* **Top States:** California (`CA` — 6,894), New York (`NY` — 3,701), Florida (`FL` — 2,773), and Texas (`TX` — 2,664).

## Key Domain Terms

* **DTI (Debt-to-Income Ratio):** Monthly debt payments divided by monthly income; lower DTI signals stronger repayment capacity.

* **Grade / Sub-Grade:** Credit risk tiers (`A` = lowest risk/interest, `G` = highest risk/interest).

* **Good Loan vs. Bad Loan:** `Fully Paid` and `Current` loans are classified as Good; `Charged Off` (written-off defaults) are classified as Bad.

* **MTD / PMTD / MoM:** Month-to-Date (Dec 2021), Previous Month-to-Date (Nov 2021), and Month-over-Month percentage change.

