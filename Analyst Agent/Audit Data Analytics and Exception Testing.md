# Analyst Agent Demo: Audit Data Analytics and Exception Testing

> **Scenario:** An audit team is reviewing the accounts payable process and operational risks of a fictional organization, Contoso Financial Services. All workbook records are synthetic. An exception is an item for investigation, not proof of fraud or a confirmed control failure.

## Learning objectives
- Use Microsoft 365 Copilot **Analyst** to explore Excel transaction data.
- Detect possible duplicates, missing evidence, threshold-related patterns, and outliers.
- Quantify potential exposure and prepare a risk-based audit testing plan.

## Required asset

Download or add **`Contoso_Audit_Risk_Demo.xlsx`** to this GitHub folder. The workbook includes:

| Worksheet | Contents | Records |
|---|---|---:|
| `START_HERE` | Dataset guide and known planted anomalies | Reference |
| `AP_Transactions` | Vendor invoices, amounts, approvals, payment dates | 1,000 |
| `Operational_Incidents` | Incident categories, severity, financial impact, resolution time | 150 |
| `Loan_Portfolio` | Loan exposures, sectors, risk ratings, days past due | 500 |

**Presenter note:** The `START_HERE` sheet contains deliberately planted test cases. Use it to check Analyst's findings, but do not include it in the prompt's analytical evidence. Other anomalies may occur naturally in the synthetic dataset.

## Setup
1. Open **Analyst** under Agents in Microsoft 365 Copilot.
2. Attach `Contoso_Audit_Risk_Demo.xlsx`.
3. Tell Analyst to use the named data worksheet, not `START_HERE`.
4. Run the prompts below in sequence.

## Demo 1: Accounts payable exception testing

### Prompt

```text
Act as an audit data analytics specialist. Analyze only the AP_Transactions worksheet in the attached workbook. Do not use START_HERE to generate findings.

Perform these tests:
1. Identify potential duplicate invoices using Vendor_ID, Amount_INR, Invoice_Date, and normalized Invoice_Number. Also flag possible duplicates where vendor, amount, and date match but invoice numbers differ.
2. Flag invoice amounts within 5% below the recorded Approval_Limit_INR.
3. Identify transactions where Approved_By is blank.
4. Identify unusually large invoice amounts, explaining the statistical or rule-based method.
5. Summarize counts and INR values by exception type, and calculate the deduplicated value of all flagged transactions.

Create an audit exception register with Transaction_ID, Vendor_ID, Invoice_Number, Amount_INR, Exception_Type, Supporting_Evidence, and Recommended_Follow_Up.

Show calculations and assumptions. Do not call any flagged transaction fraudulent or a confirmed violation. A blank approver field is missing evidence, not proof that approval did not occur.
```

### Follow-up: Sample selection

```text
Select up to 15 transactions for judgmental, risk-based manual testing. Include the transaction IDs, exception categories, selection rationale, and supporting documents to request. Do not describe the sample as statistically representative.
```

### Follow-up: Executive summary

```text
Prepare a one-page summary for an audit manager. Include the number of records tested, potential exception counts, total flagged value without double counting, top risk themes, data limitations, and recommended next steps. Separate observations from unverified explanations.
```

## Demo 2: Operational risk and incident analysis

### Prompt

```text
Analyze only the Operational_Incidents worksheet in the attached workbook.

1. Calculate total incidents and total recorded financial impact in INR.
2. Group incident counts and financial impact by category, severity, and site.
3. Calculate average and median resolution time by category.
4. Identify repeated patterns, unusually costly incidents, and unusually long resolution times.
5. Flag missing or inconsistent fields.

Create suitable charts, a ranked list of incidents for follow-up, and five recommended control-testing procedures. Quote the incident IDs and figures supporting each observation. Do not claim a root cause has been verified solely from patterns in the data.
```

## Demo 3: Credit exposure exploration (optional)

### Prompt

```text
Analyze only the Loan_Portfolio worksheet.

Calculate total outstanding exposure, exposure by sector and risk rating, and the value and percentage of exposure with Days_Past_Due > 0 and >= 90. Identify concentration patterns and the ten largest overdue exposures. Create charts and a data-quality checklist.

Do not classify loans as regulatory non-performing assets or defaults without applicable definitions and supporting evidence.
```

## Presenter flow (12–15 minutes)
1. **Set the context (2 min):** An audit team needs to identify transactions worth reviewing.
2. **Attach workbook (1 min):** Show the three data worksheets and explain that records are synthetic.
3. **Run AP analysis (5 min):** Discuss duplicate logic, missing approvers, threshold flags, and outliers.
4. **Run a follow-up (3 min):** Convert exceptions into a manual testing sample.
5. **Review known test cases (2 min):** Compare with `START_HERE` without treating it as source evidence.
6. **Close (1–2 min):** Analyst supports audit analytics; findings require independent validation.

## Quality checks
- Reconcile totals to the original Excel data.
- Avoid double counting transactions flagged by multiple tests.
- Explain threshold and outlier rules; do not treat a flag as proof of wrongdoing.
- Confirm currency is INR and resolution times are hours.
- Check transaction IDs before sharing any report.

## Reference
- [Get started with Analyst in Microsoft Copilot](https://support.microsoft.com/en-au/microsoft-365-copilot/get-started-with-analyst-in-microsoft-365-copilot)
