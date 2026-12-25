# 🏦 Bank Loan Portfolio Analysis | Excel, SQL & Power BI

## 📌 Project Overview

This end-to-end data analytics project focuses on analyzing a bank's historical loan portfolio to evaluate lending trends, credit risk, loan repayment performance, and borrower characteristics.

The project analyzes approximately **40,000 loan records from 2007 to 2011** using Microsoft Excel, MySQL, and Power BI to transform financial data into meaningful business insights.

An interactive Power BI dashboard was developed to provide a comprehensive understanding of loan distribution, charged-off loans, repayment performance, and customer profiles.

---

## 🎯 Business Problem & Objectives

Financial institutions need to understand their loan portfolios to monitor credit risk, evaluate repayment performance, and support informed lending decisions.

The primary objectives of this project are:

- Analyze overall loan portfolio size and lending trends.
- Evaluate loan distribution across states, purposes, and credit grades.
- Identify loan segments with higher historical charged-off rates.
- Assess funded amounts, principal repayment, and interest received.
- Understand borrower financial characteristics and employment profiles.
- Develop an interactive dashboard to support data-driven decision-making.

---

## 📂 About the Dataset

| Attribute | Description |
|---|---|
| Industry | Banking & Financial Services |
| Dataset | Bank Finance |
| Total Loan Records | Approximately 40,000 |
| Loan Issue Period | 2007–2011 |
| Data Sources | Finance 1 and Finance 2 |
| Data Type | Loan-level financial and borrower records |
| Master Table | bank finance_master |

### Key Data Fields

| Column Name | Description |
|---|---|
| id | Unique loan identifier |
| member_id | Customer identifier |
| loan_amnt | Original loan amount |
| funded_amnt | Funded loan amount |
| int_rate | Interest rate |
| term | Loan repayment duration |
| grade | Credit grade |
| loan_status | Recorded loan status |
| annual_inc | Annual borrower income |
| dti | Debt-to-income ratio |
| purpose | Purpose of the loan |
| addr_state | Borrower's state |
| issue_d | Loan issuance date |
| total_pymnt | Total amount received |
| total_rec_prncp | Principal received |
| total_rec_int | Interest received |
| home_ownership | Home ownership status |
| emp_length | Employment duration |
| verification_status | Income verification status |

---

## 🛠️ Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data exploration, preparation, cleaning and validation |
| MySQL | Data integration, SQL queries, aggregation and analysis |
| Power BI | Interactive dashboards and data visualization |
| DAX | Calculated measures and KPI development |
| GitHub | Project documentation and portfolio management |

---

## 🔄 Project Workflow

### 1. Data Exploration & Preparation – Excel

- Reviewed the Finance 1 and Finance 2 datasets.
- Examined data structure, column types and missing values.
- Checked data consistency and prepared records for further analysis.

### 2. Data Integration & Analysis – MySQL

- Imported both finance datasets into MySQL.
- Integrated the datasets to create a master table.
- Performed data aggregation and analytical queries.
- Analyzed loan distribution, credit risk and repayment performance.

### 3. Dashboard Development – Power BI

- Imported the master dataset into Power BI.
- Created DAX measures for key business metrics.
- Developed four analytical dashboard pages and one navigation page.
- Implemented interactive filters and page navigation.
- Maintained consistent formatting, KPI cards and visual layouts.

### 4. Business Insights & Reporting

- Interpreted dashboard results.
- Identified important lending and credit risk patterns.
- Developed business recommendations.
- Prepared a detailed project report documenting the analysis.

---

## 📊 Key Performance Indicators (KPIs)

### Portfolio Overview

| KPI | Value |
|---|---:|
| Total Loan Amount | $446M |
| Total Funded Amount | $435M |
| Total Loan Applications | 40K |
| Average Interest Rate | 12.02% |

### Credit Risk Analysis

| KPI | Value |
|---|---:|
| Charged Off Rate | 14.17% |
| Charged Off Loans | 6K |
| Loan Amount (Charged Off) | $68M |
| Average Debt-to-Income Ratio | 13.32% |

### Loan Performance Analysis

| KPI | Value |
|---|---:|
| Total Funded Amount | $435M |
| Total Amount Received | $483M |
| Principal Received | $388.96M |
| Interest Received | $90M |

### Borrower Profile Analysis

| KPI | Value |
|---|---:|
| Total Customers | 40K |
| Average Annual Income | $68.97K |
| Average Loan Amount | $11.22K |
| Average Debt-to-Income Ratio | 13.32% |

*Note: KPI values are rounded according to their display in the Power BI dashboard. K represents thousands and M represents millions.*

---

## 📈 Power BI Dashboard

The Power BI report consists of five pages, including one navigation page and four analytical pages.

Each analytical page contains four KPI cards and four charts, providing a consistent, organized and user-friendly dashboard experience.

### 1. Index Page

The index page provides easy navigation to all four analytical sections of the dashboard.

![Index Page](images/Index%20Page.png)

---

### 2. Bank Loan Portfolio Analysis – Overview

Provides a consolidated overview of the loan portfolio, including lending volume, geographic distribution, loan purposes and historical issuance trends.

**Visualizations:**

- Top 10 States by Loan Amount
- Loan Issuance Trend
- Loan Amount by Purpose
- Loans by Credit Grade

**Interactive Filters:**

- Credit Grade
- Loan Purpose
- State
- Loan Status
- Loan Term

![Bank Loan Portfolio Overview](images/Overview.png)

---

### 3. Credit Risk Analysis

Evaluates historical credit risk by analyzing charged-off rates and loan amounts associated with charged-off loans across different lending segments.

**Visualizations:**

- Charged Off Rate by Credit Grade
- Charged Off Loan Amount by Grade
- Charged Off Rate by Loan Purpose
- Charged Off Rate by Loan Term

![Credit Risk Analysis](images/Risk%20Analysis.png)

---

### 4. Loan Performance Analysis

Evaluates repayment performance by comparing funded amounts, principal repayments, interest received and unrepaid funded principal.

**Visualizations:**

- Principal vs Interest
- Funded vs Received Over Time
- Amount Received by Loan Status
- Unpaid Funded Principal by Grade

![Loan Performance Analysis](images/Performance%20Analysis.png)

---

### 5. Borrower Profile Analysis

Analyzes borrower characteristics to understand customer profiles, financial conditions, employment patterns and loan preferences.

**Visualizations:**

- Home Ownership Distribution
- Loan Purpose Distribution
- Employment Length
- Verification Status

![Borrower Profile Analysis](images/Customer%20Analysis.png)

---

## 💡 Key Business Insights

### Loan Portfolio & Lending Trends

- The bank's portfolio recorded approximately **$446 million in loan amount** and **$435 million in funded amount**.
- Annual loan amounts increased from approximately **$2 million in 2007 to $261 million in 2011**, indicating significant growth in lending volume.
- California recorded the highest loan amount among the states.
- Debt consolidation was the leading loan purpose.
- Grade B represented the largest number of loan records, followed by Grade A.

### Credit Risk Insights

- The overall historical charged-off rate was **14.17%**.
- Grade G recorded the highest charged-off rate of **31.96%**, compared with **5.97%** for Grade A.
- Loans with a 60-month term recorded a charged-off rate of **22.60%**, compared with **11.09%** for 36-month loans.
- Small business loans recorded a relatively high charged-off rate of **25.98%**.
- Grade B recorded the highest original loan amount associated with charged-off loans, at approximately **$15.5 million**.

### Loan Performance Insights

- The portfolio recorded approximately **$483 million in total payments received**.
- Principal received amounted to **$388.96 million**, while interest received amounted to approximately **$90 million**.
- Fully paid loans contributed **86.87% of the total amount received**.
- Grade C recorded the highest unpaid funded principal of approximately **$10 million**, followed by Grade B at **$9.8 million**.

### Customer Insights

- The average annual borrower income was approximately **$68,970**.
- The average loan amount was approximately **$11,220**.
- Renters represented **47.58%** of the home ownership distribution, followed by mortgage holders at **44.46%**.
- Borrowers with more than 10 years of employment represented the largest employment group.
- Approximately **42.60%** of the verification status distribution was classified as not verified.

---

## 📋 Business Recommendations

- Strengthen credit risk monitoring for loan grades with higher historical charged-off rates.
- Review repayment patterns for longer-duration loans.
- Monitor loan concentration across geographical regions and borrowing purposes.
- Track principal repayments, interest received and unpaid funded principal separately.
- Evaluate borrower income, employment history and verification status alongside repayment outcomes.

---

## 🔍 Analytical Considerations

- The charged-off rate represents historical loan outcomes, not a prediction of future defaults.
- Loan amounts associated with charged-off loans do not represent actual net financial losses.
- Total amounts received include principal, interest and potentially other payment components and should not be interpreted as net profit.
- Year-wise repayment comparisons are grouped by loan issuance year.
- Unpaid funded principal is calculated as funded amount minus principal received and may include charged-off balances.

---

## 🏆 Project Outcome & Conclusion

This project demonstrates an end-to-end data analytics workflow, from data preparation and SQL-based analysis to interactive dashboard development and business reporting.

The Power BI dashboard provides a structured view of loan portfolio growth, credit risk, repayment performance and borrower characteristics.

The analysis highlights important historical lending patterns and supports informed discussion of credit risk monitoring, portfolio management and repayment performance.

---

## 📄 Detailed Project Report

A comprehensive **15-page project report** has been prepared covering:

- Executive Overview
- Project Foundation
- Technical Methodology
- Data Scope and Quality Framework
- Portfolio Overview
- Credit Risk Assessment
- Loan Performance Evaluation
- Borrower Profile Analysis
- Key Takeaways and Recommendations

[View Detailed Project Report (PDF)](report/Bank%20Loan%20Portfolio%20Analysis%20Report%20-%20Updated.pdf)

---

## 📁 Repository Structure

```text
bank_loan_portfolio_analysis_excel_sql_powerbi/
│
├── dashboard/
│   └── Power BI Dashboard
│
├── data/
│   └── Finance Datasets
│
├── images/
│   ├── Index Page.png
│   ├── Overview.png
│   ├── Risk Analysis.png
│   ├── Performance Analysis.png
│   └── Customer Analysis.png
│
├── report/
│   └── Bank Loan Portfolio Analysis Report - Updated.pdf
│
├── scripts/
│   └── SQL Scripts
│
└── README.md
```

---

## 🚀 How to Use This Project

1. Download or clone the repository.
2. Explore the datasets available in the `data` folder.
3. Execute the SQL scripts available in the `scripts` folder.
4. Open the Power BI dashboard using Power BI Desktop.
5. Configure the database connection if a data refresh is required.
6. Explore the interactive filters and analytical dashboard pages.
7. Refer to the detailed project report for business insights and recommendations.

---

## 👩‍💻 Skills Demonstrated

- Data Cleaning & Preparation
- Exploratory Data Analysis
- SQL Queries & Data Integration
- Data Modeling
- DAX Measures
- KPI Development
- Power BI Dashboard Development
- Financial Data Analysis
- Business Intelligence
- Data Visualization & Reporting

---

## 👤 Author

**Shaily Gupta**

Data Analyst | Excel | SQL | Power BI

- [LinkedIn](https://www.linkedin.com/in/shailygupta05/)
- [GitHub](https://github.com/shailygupta-05)
