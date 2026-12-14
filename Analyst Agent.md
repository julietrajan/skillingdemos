# Analyst Agent Demo | KPMG-Relevant Audit and Risk Analytics

> **Demo disclaimer:** Contoso Financial Services and all transactions are fictional. Use synthetic data only. Flags are audit leads, not findings of fraud or confirmed control failures.

## Scenario
An advisory and audit analytics team is reviewing the accounts payable process and operational risk events of a fictional financial services client. The team must identify exceptions, quantify exposure, and propose follow-up testing.

## Learning objectives
- Use **Analyst in Microsoft 365 Copilot** with an Excel workbook.
- Demonstrate calculations, anomaly detection, grouping, and charts.
- Convert flagged transactions into an evidence-based audit exception register.

## Required demo asset
Create or attach a synthetic workbook named **`Contoso_Audit_Risk_Demo.xlsx`**. Recommended sheets:

| Sheet | Columns | Suggested rows |
|---|---|---:|
| `AP_Transactions` | Transaction_ID, Vendor_ID, Vendor_Name, Invoice_Number, Invoice_Date, Amount_INR, Approval_Limit_INR, Approved_By, Payment_Date | 1,000 |
| `Operational_Incidents` | Incident_ID, Date, Category, Severity, Site, Financial_Impact_INR, Resolution_Hours, Root_Cause | 150 |
| `Loan_Portfolio` (optional) | Loan_ID, Sector, Outstanding_INR, Risk_Rating, Days_Past_Due, Branch | 500 |

**Seed test cases in the synthetic data:**
- Same vendor, amount, and date with slightly different invoice-number formatting.
- Invoices just below approval thresholds.
- Blank `Approved_By` values.
- A few unusually large invoice amounts.
- Repeat operational incidents and unusually long resolution times.

> The workbook is a proposed asset specification, not an included file. If you do not already have it, create it with synthetic values before running the prompts. Tell the audience which exceptions were intentionally planted.

## Demo 1: Accounts payable exception analysis
Open **Analyst** in Microsoft 365 Copilot and attach the workbook. Paste:

```text
Act as an audit data analytics specialist reviewing the AP_Transactions worksheet of a fictional client.

1. Identify possible duplicate invoices using vendor ID, amount, invoice date, and normalized invoice number. Also flag potential duplicates with the same vendor, amount, and date even when invoice numbers differ.
2. Identify invoices within 5% below their recorded approval limit.
3. Flag transactions with a blank Approved_By field.
4. Identify unusually large invoice amounts and explain the outlier method used.
5. Calculate the number and total INR value of transactions flagged in each category, and the deduplicated total value of all flagged transactions.

Create an exception register with Transaction_ID, Vendor_ID, Amount_INR, Exception_Type, Supporting_Fields, and Recommended_Follow_Up.

Explain calculations and assumptions. Do not call any flagged transaction fraudulent or a confirmed control failure. Do not infer that a missing approver means no approval occurred outside this dataset.
```

### Follow-up: Audit planning

```text
From the exception register, propose a risk-based sample of up to 15 transactions for manual testing. Include the selection rationale, exception category, transaction IDs, and the evidence an auditor should request. Clearly state that the selection is judgmental rather than statistically representative.
```

## Demo 2: Operational risk analysis

```text
Analyze the Operational_Incidents worksheet as an operational risk advisor.

Calculate:
- Total incidents and total recorded financial impact.
- Incident counts and financial impact by category, severity, and site.
- Average and median resolution hours by category.
- Repeat patterns and unusually high-impact incidents.

Create clear charts and a summary of the five most important observations. Include the relevant numbers and incident IDs. Recommend follow-up control tests, but distinguish patterns from verified root causes. Flag missing or inconsistent data.
```

## Demo 3: Credit portfolio exploration (optional)

```text
Analyze the Loan_Portfolio worksheet. Calculate total outstanding exposure, exposure by sector and risk rating, and the share of outstanding exposure with Days_Past_Due > 0 and >= 90. Identify concentration patterns and the ten largest overdue exposures. Create charts and highlight data-quality issues. Do not label a loan a regulatory NPA or default without applicable definitions and supporting data.
```

## Presenter talk track
1. **Set the scene:** “We have transaction-level evidence and need to identify items worth testing.”
2. **Attach workbook:** Explain that it contains synthetic client-style data.
3. **Run AP analysis:** Show exception register, calculations, and potential duplicates.
4. **Ask follow-up:** Turn anomalies into an audit testing plan.
5. **Run incident analysis:** Show how the same agent handles a second structured dataset.
6. **Close:** “Analyst accelerates exploration; auditors still validate source data, methodology, and exceptions.”

## What to validate live
- Do calculated totals reconcile to the workbook?
- Are duplicate transactions counted once in the overall exposure total?
- Are blank approvals described as missing evidence rather than confirmed violations?
- Are outlier methods and thresholds explained?
- Do charts use the correct units (INR, hours, counts)?

## Suggested timing
- Introduction and attachment: 2 minutes
- AP analysis: 5–8 minutes (execution time varies)
- Follow-up testing plan: 3 minutes
- Operational risk analysis: 4 minutes
- Wrap-up: 1 minute

## Reference
- [Microsoft Support: Get started with Analyst](https://support.microsoft.com/en-au/microsoft-365-copilot/get-started-with-analyst-in-microsoft-365-copilot)
