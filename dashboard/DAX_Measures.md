# DAX Measures — Bank Loan Portfolio Analysis

The following measures are used in the final Power BI report. They were documented from the exported DAX expressions and the latest report's visual field assignments. All use the `bank finance_master` model table. This document focuses on the measures used by the report rather than unused or duplicate measures.

## Portfolio Overview

### Total Loan Amount
```dax
Total Loan Amount =
SUM('bank finance_master'[loan_amnt])
```
Sum of the recorded loan amounts.

### Total Funded Amount
```dax
Total Funded Amount =
SUM('bank finance_master'[funded_amnt])
```
Sum of funds allocated to the loans. Also used on the Performance page.

### Total Loan Applications
```dax
Total Loan Applications =
COUNT('bank finance_master'[id])
```
Counts nonblank loan IDs (loan records). The calculation represents loan count when each loan ID is unique. It does not necessarily include rejected applications.

### Average Interest Rate
```dax
Average Interest Rate =
AVERAGE('bank finance_master'[int_rate])
```
Arithmetic mean of the recorded loan interest rates. Percentage display.

## Credit Risk Analysis

### Charged Off Loans
```dax
Charged Off Loans =
CALCULATE(
    COUNT('bank finance_master'[id]),
    'bank finance_master'[loan_status] = "Charged Off"
)
```
Counts loan records recorded as Charged Off.

### Charged Off Rate
```dax
Charged Off Rate =
DIVIDE(
    [Charged Off Loans],
    [Total Loan Applications]
)
```
Percentage of loan records classified as Charged Off. The result is a historical status-based proportion, not an annual default probability.

### Loan Amount (Charged Off)
```dax
Loan Amount (Charged Off) =
CALCULATE(
    SUM('bank finance_master'[loan_amnt]),
    'bank finance_master'[loan_status] = "Charged Off"
)
```
Sum of the original loan amounts for charged-off records. This is not the actual net amount written off or lost. The measure was renamed from Charged Off Amount.

### Avg DTI %
```dax
Avg DTI % =
AVERAGE('bank finance_master'[dti]) / 100
```
Average reported debt-to-income ratio, converted from percentage-point values to decimal form for percentage display. Also used on Customer Insights.

## Loan Performance Analysis

### Total Amount Received
```dax
Total Amount Received =
SUM('bank finance_master'[total_pymnt])
```
Total recorded payments received, potentially including components other than principal and interest.

### Principal Received
```dax
Principal Received =
SUM('bank finance_master'[total_rec_prncp])
```
Sum of principal repayments received. Used consistently in both the KPI and the Principal vs Interest visual.

### Interest Received
```dax
Interest Received =
SUM('bank finance_master'[total_rec_int])
```
Sum of recorded interest received.

### Outstanding Principal
```dax
Outstanding Principal =
SUM('bank finance_master'[funded_amnt])
    - SUM('bank finance_master'[total_rec_prncp])
```
Displayed in the chart titled **Unrepaid Funded Principal by Grade**. The expression calculates funded amount less principal repayments; it can include charged-off balances and is not necessarily the current outstanding principal.

## Customer Insights

### Total Customers
```dax
Total Customers =
DISTINCTCOUNT('bank finance_master'[member_id])
```
Counts distinct member identifiers. This assumes valid, nonblank member IDs.

### Average Annual Income
```dax
Average Annual Income =
AVERAGE('bank finance_master'[annual_inc])
```
Mean annual income across available loan records. Borrowers with multiple loans may be represented more than once in this average.

### Average Loan Amount
```dax
Average Loan Amount =
AVERAGE('bank finance_master'[loan_amnt])
```
Mean recorded loan amount per loan record.

## Report filter context

Credit grade, loan purpose, state and loan term slicers are synced across the four analytical pages. Loan Status is confined to Overview so that charge-off measures continue to compare outcomes across statuses. The Top 10 States filter is intended only for the Top 10 States by Loan Amount visual.

## DAX functions used

| Function | Purpose |
|---|---|
| SUM | Aggregate monetary values |
| COUNT | Count nonblank loan identifiers |
| DISTINCTCOUNT | Count distinct borrower identifiers |
| AVERAGE | Calculate arithmetic means |
| CALCULATE | Evaluate an expression under a specified filter |
| DIVIDE | Calculate a ratio with safe handling of a zero denominator |

The model may retain unused measures, including Principal Repaid (a duplicate of Principal Received), Avg Revol Util and Avg Revol Util %, Avg Emp Length, Loan Count and Collection Rate (%). They are not required to reproduce the displayed KPIs.
