# Bank Loan Portfolio Analysis | Excel, SQL & Power BI

An end-to-end data analysis project exploring historical consumer loan records to understand portfolio growth, credit risk, repayment performance and borrower characteristics.

## Project Overview

This project analyzes approximately 40,000 consumer loan records from 2007 to 2011 using Microsoft Excel, SQL (MySQL) and Power BI.

The interactive Power BI dashboard consists of one navigation page and four analytical pages, each containing four KPI cards and four charts.

## Objectives

- Analyze overall loan portfolio performance.
- Identify loan issuance trends across years, states and loan purposes.
- Evaluate credit risk based on credit grades, loan purposes and loan terms.
- Analyze funded amounts, principal repayments and interest received.
- Understand borrower characteristics and financial profiles.

## Dataset

- **Domain:** Banking and Financial Services
- **Loan Records:** Approximately 40,000
- **Loan Issue Period:** 2007–2011
- **Source:** Two finance datasets integrated into a master table.

The dataset includes information related to loan amounts, funded amounts, interest rates, loan status, credit grades, annual income, employment length and repayment details.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data exploration, preparation and validation |
| MySQL | Data integration, SQL queries and KPI analysis |
| Power BI | Interactive dashboards and data visualization |
| DAX | KPI calculations and analytical measures |

## Project Workflow

1. Data exploration and preparation using Excel.
2. Integration of finance datasets using SQL.
3. Creation of a master table and execution of analytical queries.
4. Data visualization and DAX measure creation in Power BI.
5. Dashboard development and identification of business insights.

## Key Performance Indicators

### Portfolio Overview

| KPI | Value |
|---|---:|
| Total Loan Amount | 446M |
| Total Funded Amount | 435M |
| Total Loan Applications | 40K |
| Average Interest Rate | 12.02% |

### Credit Risk Analysis

| KPI | Value |
|---|---:|
| Charged Off Rate | 14.17% |
| Charged Off Loans | 6K |
| Loan Amount (Charged Off) | 68M |
| Average DTI | 13.32% |

### Loan Performance Analysis

| KPI | Value |
|---|---:|
| Total Funded Amount | 435M |
| Total Amount Received | 483M |
| Principal Received | 388.96M |
| Interest Received | 90M |

### Borrower Profile Analysis

| KPI | Value |
|---|---:|
| Total Customers | 40K |
| Average Annual Income | 68.97K |
| Average Loan Amount | 11.22K |
| Average DTI | 13.32% |

**Note:** K represents thousand and M represents million. Figures are rounded as displayed in the dashboard.

## Dashboard Preview

### 1. Index Page

Provides easy navigation between the four analytical dashboard pages.

![Index Page](images/Index%20Page.png)

### 2. Bank Loan Portfolio Overview

Provides an overall summary of loan issuance, funding and loan distribution.

![Portfolio Overview](images/Overview.png)

**Visualizations:**

- Top 10 States by Loan Amount
- Loan Issuance Trend
- Loan Amount by Purpose
- Loans by Grade

**Interactive Filters:**

- Credit Grade
- Loan Purpose
- State
- Loan Status
- Loan Term

### 3. Credit Risk Analysis

Identifies historical charge-off patterns across different loan categories.

![Credit Risk Analysis](images/Risk%20Analysis.png)

**Visualizations:**

- Charged Off Rate by Credit Grade
- Charged Off Loan Amount by Grade
- Charged Off Rate by Loan Purpose
- Charged Off Rate by Loan Term

### 4. Loan Performance Analysis

Evaluates loan funding, repayment performance and interest received.

![Loan Performance Analysis](images/Performance%20Analysis.png)

**Visualizations:**

- Principal vs Interest
- Funded vs Received Over Time
- Amount Received by Loan Status
- Unrepaid Funded Principal by Grade

### 5. Borrower Profile Analysis

Provides insights into borrowers' financial and employment characteristics.

![Borrower Profile Analysis](images/Customer%20Analysis.png)

**Visualizations:**

- Home Ownership Distribution
- Loan Purpose Distribution
- Employment Length
- Verification Status

## Dashboard Features

- Interactive KPI cards and visualizations.
- Consistent layout across all analytical pages.
- Centralized slicers on the Overview page.
- Synced filters for credit grade, loan purpose, state and loan term.
- Loan status filter restricted to the Overview page.
- Page navigation buttons.
- DAX-based KPI calculations.

## Key Findings

### Portfolio Overview

- Total loan amount increased from approximately 2M in 2007 to 261M in 2011.
- California recorded the highest loan amount among the states.
- Debt consolidation was the leading loan purpose.
- Grade B had the highest number of loan records, at approximately 12K.

### Credit Risk

- The overall observed charged-off rate was 14.17%.
- Grade G recorded the highest charged-off rate of 31.96%, while Grade A recorded the lowest rate of 5.97%.
- The charged-off rate for 60-month loans was 22.60%, compared to 11.09% for 36-month loans.
- Small-business loans recorded the highest charged-off rate by loan purpose, at 25.98%.
- Grade B had the highest original loan amount associated with charged-off loans, at approximately 15.5M.

### Loan Performance

- The total funded amount was approximately 435M, while the total amount received was 483M.
- Principal received amounted to 388.96M, and interest received was approximately 90M.
- Fully paid loans contributed 86.87% of the total amount received.
- Grade C recorded the highest unrepaid funded principal, at approximately 10M.

### Borrower Profile

- The average annual income was approximately 68.97K.
- The average loan amount was approximately 11.22K.
- Renters represented 47.58% of the home ownership distribution, followed by mortgage holders at 44.46%.
- Approximately 8.9K customers had an employment length of 10 years or more.
- Approximately 42.60% of the verification-status distribution was not verified.

## Business Recommendations

- Monitor credit grades and loan terms with higher historical charged-off rates.
- Review loan performance across different borrowing purposes.
- Track principal repayments and interest received separately.
- Monitor unrepaid funded principal across credit grades.
- Analyze borrower income, employment and verification characteristics alongside repayment outcomes.

## Limitations

- The analysis is based on historical loan data and does not predict future defaults.
- Charged-off loan amount represents the original loan amount of charged-off records, not the actual financial loss.
- Unrepaid funded principal may include amounts associated with charged-off loans.
- Total amount received should not be interpreted as net profit.
- Performance trends are grouped by loan issue year rather than actual payment year.

## Repository Structure

```text
bank_loan_portfolio_analysis_excel_sql_powerbi/
│
├── dashboard/
├── data/
├── images/
│   ├── Index Page.png
│   ├── Overview.png
│   ├── Risk Analysis.png
│   ├── Performance Analysis.png
│   └── Customer Analysis.png
├── report/
├── scripts/
└── README.md
```

| Folder | Description |
|---|---|
| [dashboard](dashboard/) | Power BI dashboard and DAX documentation |
| [data](data/) | Source finance datasets |
| [images](images/) | Dashboard screenshots |
| [report](report/) | Project report |
| [scripts](scripts/) | SQL scripts and analytical queries |

## How to Use

1. Download or clone this repository.
2. Explore the source datasets.
3. Execute the SQL scripts in MySQL.
4. Open the Power BI dashboard using Power BI Desktop.
5. Configure the data source connection if a refresh is required.
6. Explore the dashboard using filters and navigation buttons.

## Conclusion

This project demonstrates the use of Excel, SQL and Power BI to transform raw financial data into meaningful business insights through data preparation, analysis, DAX calculations and interactive dashboard development.

## Author

**Shaily Gupta**

Data Analyst | Excel | SQL | Power BI

[GitHub](https://github.com/shailygupta-05)
