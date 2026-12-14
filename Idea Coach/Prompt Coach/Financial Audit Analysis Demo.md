# Prompt Coach | Financial Audit Analysis Demo

**Audience:** KPMG audit and advisory professionals  
**Scenario:** Improve an ambiguous request for accounts payable analysis.  
**Demo objective:** Show how Prompt Coach makes AI instructions more precise and evidence-oriented.

> Fictional dataset only. An anomaly is not proof of fraud or an incorrect payment.

## Presenter setup

A consultant has a small accounts payable extract and asks Copilot to 'find problems.' Start with the weak prompt below, then use Prompt Coach to improve it. Optionally run the improved prompt against the sample dataset in Excel.

## Weak starting prompt

```text
Analyze this financial data and find problems.
```

## Prompt 1: Improve the instruction

```text
Act as my Prompt Coach. Improve this weak prompt for an audit consultant reviewing a fictional accounts payable dataset:

"Analyze this financial data and find problems."

The improved prompt must ask for potential duplicates (same vendor and amount, including differently formatted invoice IDs), unusually high-value invoices, missing or pending approvals, and data-quality issues.

Specify the expected table columns: Invoice ID, Vendor, Amount, Flag, Evidence, and Follow-up Question. Require the analysis to distinguish suspected anomalies from confirmed findings. Explain what makes the improved prompt stronger.
```

## Prompt 2: Improve reliability

```text
Review the improved accounts payable analysis prompt for unsupported conclusions and ambiguity.

Revise it to require explicit detection criteria, a user-supplied materiality threshold, transparent handling of missing fields, no invented policy rules, no fraud conclusions from anomalies alone, and citations to exact source rows where available.

If the dataset lacks information needed to verify a finding, instruct the model to say so and recommend human review.
```

## Prompt 3: Create a reusable template

```text
Turn the revised prompt into a reusable template for audit teams. Include placeholders for [CLIENT], [PERIOD], [DATASET], [HIGH_VALUE_THRESHOLD], [DUPLICATE_MATCHING_RULE], [APPROVAL_POLICY], and [OUTPUT_FORMAT].

Include a short pre-flight checklist for data quality and a standard output structure: executive summary, exception table, limitations, and next validation steps.
```

## Sample Excel-ready data

Copy the CSV below into a file or Excel sheet named `AP_Transactions`. All entries are fictional.

```csv
Invoice ID,Vendor,Amount USD,Approval Status,Payment Date
INV-1001,Alpha Consulting,12500,Approved,2026-11-05
INV-1002,Beta Solutions,8200,Approved,2026-11-06
INV-1003,Alpha Consulting,12500,Approved,2026-11-05
INV-1004,Delta Services,45000,Pending,2026-11-08
INV-1005,Gamma Technologies,6750,Approved,2026-11-09
INV-1006,Beta Solutions,8200,Missing,2026-11-10
INV-1007,Omega Systems,75000,Approved,2026-11-11
INV-1008,Alpha Consulting,12500,Approved,2026-11-12
```

## Optional execution prompt

After Prompt Coach generates a stronger prompt, paste that prompt into Copilot with the dataset attached. For a demo threshold, specify **USD 25,000** as a hypothetical high-value review threshold, not as a client policy.

## Presenter takeaway

Prompt Coach improves the question before the analysis begins. Contrast the vague request with the structured, auditable output specification.
