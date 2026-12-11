# Copilot for Finance — Demo Prompts

Demo prompts for a Microsoft 365 Copilot session for finance teams, using **Copilot Chat** and **Copilot in Word**. All prompts follow one storyline about the fictional company **Contoso Ltd**.

> **Note:** Contoso Ltd, its people and all figures are fictional and for training purposes only. Time-saved figures are illustrative estimates.

## Storyline

It is day 3 of the November 2026 month-end close at Contoso Ltd. **Alice Brown, FP&A Lead**, has just come out of the close review. Operating expenses are over budget, there may be issues in the accounts-payable run, and the Controller suspects some Sales offsite claims broke travel policy. Alice has a workbook, a page of rough notes and a travel policy, and a CFO memo is due on Monday.

## Sample files

Upload these to OneDrive and reference them with `/` in Copilot.

| File | What's in it |
|---|---|
| `Contoso_Finance_BvA_Nov2026.xlsx` | Sheets: `BvA_Nov2026` (budget vs actual), `AP_Invoices_Nov`, `TandE_Claims_Nov`, `ReadMe` |
| `Contoso_Nov2026_Close_Notes.docx` | Rough notes from the close review meeting |
| `Contoso_Travel_and_Expense_Policy.docx` | 10-section travel and expense policy |

## Prompt index

| # | App | Prompt | Level | Time saved |
|---|---|---|---|---|
| [C1](#c1--explain-the-november-budget-variances) | Copilot Chat | Explain the November budget variances | Intermediate | 40 min |
| [C2](#c2--hunt-for-ap-anomalies-before-payment-run) | Copilot Chat | Hunt for AP anomalies before payment run | Intermediate | 55 min |
| [C3](#c3--check-te-claims-against-company-policy) | Copilot Chat | Check T&E claims against company policy | Intermediate | 35 min |
| [C4](#c4--ask-the-policy-a-quick-question) | Copilot Chat | Ask the policy a quick question | Beginner | 17 min |
| [C5](#c5--reconcile-the-meeting-notes-with-the-numbers) | Copilot Chat | Reconcile the meeting notes with the numbers | Advanced | 25 min |
| [W1](#w1--draft-the-cfo-variance-memo-from-rough-notes) | Word | Draft the CFO variance memo from rough notes | Intermediate | 75 min |
| [W2](#w2--turn-the-notes-into-an-action-tracker) | Word | Turn the notes into an action tracker | Beginner | 22 min |
| [W3](#w3--rewrite-for-a-different-audience) | Word | Rewrite for a different audience | Beginner | 18 min |
| [W4](#w4--draft-the-policy-exception-note-to-sales) | Word | Draft the policy-exception note to Sales | Intermediate | 40 min |
| [W5](#w5--summarise-and-stress-test-the-te-policy) | Word | Summarise and stress-test the T&E policy | Advanced | 25 min |

## Copilot Chat prompts

Run these in Microsoft 365 Copilot Chat. Type `/` to attach the files named at the start of each prompt.

### C1 — Explain the November budget variances

**Level:** Intermediate  
**Files:** Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** variance, FP&A, analysis

```text
/Contoso_Finance_BvA_Nov2026.xlsx
I'm the FP&A lead at Contoso. Using the BvA_Nov2026 sheet, give me:
1. Total budget, actual and variance for November (in $ and %).
2. The top 5 line items by absolute variance, in a table with Department, GL Account, Budget, Actual, Variance, Variance %.
3. Which departments are over budget and which are under.
4. Three questions I should ask the budget owners before Monday's leadership review.
Keep it crisp — this is for a CFO audience.
```

**Aha moment:** Copilot finds the $133.4K (4.4%) overrun and ranks Cloud Hosting, Events and Sales T&E as the top drivers — no pivot table needed.

**Time saved (illustrative):** ~40 min saved (45 → 5 min)

### C2 — Hunt for AP anomalies before payment run

**Level:** Intermediate  
**Files:** Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** audit, AP, controls

```text
/Contoso_Finance_BvA_Nov2026.xlsx
Review the AP_Invoices_Nov sheet like an internal auditor. Flag:
- Possible duplicate invoices (same vendor and amount, even if the invoice number is formatted differently)
- Any invoice above $25,000 that has only one approver
- Anything else unusual
Return a table: Invoice No, Vendor, Amount, Issue, Recommended action. Then a one-line risk summary.
```

**Aha moment:** It catches INV-4471 vs INV4471 — a $18,450 duplicate a human scan would miss — and the $42K Fabrikam invoice with a single approver.

**Time saved (illustrative):** ~55 min saved (60 → 5 min)

### C3 — Check T&E claims against company policy

**Level:** Intermediate  
**Files:** Contoso_Travel_and_Expense_Policy.docx + Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** compliance, T&E, policy

```text
/Contoso_Travel_and_Expense_Policy.docx /Contoso_Finance_BvA_Nov2026.xlsx
Compare every claim in the TandE_Claims_Nov sheet against the Contoso Travel and Expense Policy.
List each claim that breaks the policy in a table: Claim ID, Employee, Amount, Policy rule broken (quote the section number), Amount over the limit.
Then tell me how much of the Sales T&E overspend is explained by out-of-policy claims.
```

**Aha moment:** Two files, one answer: Copilot cites the policy section for each of the 4 violations — hotel, business class, meals, missing receipt.

**Time saved (illustrative):** ~35 min saved (40 → 5 min)

### C4 — Ask the policy a quick question

**Level:** Beginner  
**Files:** Contoso_Travel_and_Expense_Policy.docx  
**Tags:** policy, Q&A, self-service

```text
/Contoso_Travel_and_Expense_Policy.docx
Our Sales team wants to fly Mumbai to Bengaluru business class for a client meeting next week. Is that allowed? What is the hotel limit for that trip, and what approvals do they need? Answer in 3 bullet points and quote the policy section.
```

**Aha moment:** Instant, cited policy answers — the Controller's inbox gets lighter.

**Time saved (illustrative):** ~17 min saved (20 → 3 min)

### C5 — Reconcile the meeting notes with the numbers

**Level:** Advanced  
**Files:** Contoso_Nov2026_Close_Notes.docx + Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** reconciliation, outlook, timing vs permanent

```text
/Contoso_Nov2026_Close_Notes.docx /Contoso_Finance_BvA_Nov2026.xlsx
Cross-check the close meeting notes against the BvA_Nov2026 sheet.
1. For every variance mentioned in the notes, confirm whether the number matches the workbook.
2. List any variance over $20,000 in the workbook that the notes do NOT explain.
3. Classify each explained variance as "Timing" (will reverse) or "Permanent", with a one-line reason.
Output as a table, then suggest a revised Q4 outlook assumption for each Timing item.
```

**Aha moment:** Copilot separates timing (Partner Summit moved to Nov, commissions pulled forward) from permanent overspend (cloud on-demand rates) — the heart of real variance commentary.

**Time saved (illustrative):** ~25 min saved (30 → 5 min)

## Copilot in Word prompts

For W1 and W4, use **Draft with Copilot** on a new blank document and reference files with `/`. For W2, W3 and W5, open the existing file and use the Copilot pane.

### W1 — Draft the CFO variance memo from rough notes

**Level:** Intermediate  
**Files:** Contoso_Nov2026_Close_Notes.docx + Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** draft, memo, commentary

```text
Draft a one-page memo from Alice Brown (FP&A Lead) to the CFO titled "November 2026 Operating Expense Variance Commentary".
Use /Contoso_Nov2026_Close_Notes.docx and /Contoso_Finance_BvA_Nov2026.xlsx.
Structure: Headline (one sentence with total variance in $ and %), Key drivers (over budget), Offsetting underspends, Timing vs permanent view, Control issues found, Actions & owners, Q4 outlook implication.
Tone: concise, factual, board-ready. Use a table for the key drivers.
```

**Aha moment:** Messy bullet fragments become a CFO-ready memo with a variance table in under a minute.

**Time saved (illustrative):** ~75 min saved (90 → 15 min)

### W2 — Turn the notes into an action tracker

**Level:** Beginner  
**Files:** Contoso_Nov2026_Close_Notes.docx  
**Tags:** actions, tables, cleanup

```text
(Open Contoso_Nov2026_Close_Notes.docx, then in Copilot in Word:)
Pull every action item from this document into a table with columns: #, Action, Owner, Due date, Status (set all to "Open"). Fix any typos and expand abbreviations. Insert it at the end of the document under the heading "Action Tracker".
```

**Aha moment:** Owners and due dates hiding in scrappy notes become a clean, trackable table.

**Time saved (illustrative):** ~22 min saved (25 → 3 min)

### W3 — Rewrite for a different audience

**Level:** Beginner  
**Files:** Memo drafted in the previous card  
**Tags:** rewrite, tone, stakeholders

```text
(Select the "Key drivers" section of the memo you just drafted, then:)
Rewrite this for the Sales and Marketing leadership team: plain language, no accounting jargon, max 120 words, and end with what we need them to do before December close.
```

**Aha moment:** Same facts, new audience — finance stops rewriting the same story three times.

**Time saved (illustrative):** ~18 min saved (20 → 2 min)

### W4 — Draft the policy-exception note to Sales

**Level:** Intermediate  
**Files:** Contoso_Travel_and_Expense_Policy.docx + Contoso_Finance_BvA_Nov2026.xlsx  
**Tags:** compliance, letter, tone

```text
Using /Contoso_Travel_and_Expense_Policy.docx and the TandE_Claims_Nov sheet in /Contoso_Finance_BvA_Nov2026.xlsx, draft a courteous but firm note from Chris Taylor (Controller) to Bob Wilson (Sales Ops) about the out-of-policy claims from the Sales kickoff offsite.
Include: a table of the 4 claims with the rule broken and section reference, what will be reimbursed vs. recovered, how to request a pre-approved exception in future, and a deadline of 18 December 2026 to respond.
Tone: supportive, not accusatory.
```

**Aha moment:** Policy enforcement with the right tone — grounded in the actual policy text, not memory.

**Time saved (illustrative):** ~40 min saved (45 → 5 min)

### W5 — Summarise and stress-test the T&E policy

**Level:** Advanced  
**Files:** Contoso_Travel_and_Expense_Policy.docx  
**Tags:** summary, controls, policy review

```text
(Open Contoso_Travel_and_Expense_Policy.docx, then in Copilot in Word:)
1. Summarise this policy as a one-page "T&E Quick Guide" for employees: 8 bullets max, with the dollar limits in bold.
2. Then act as an internal auditor: list 3 gaps or ambiguities in this policy that could lead to the kind of overspend we saw at the November Sales offsite, and suggest wording to close each gap.
```

**Aha moment:** Copilot goes beyond summarising — it critiques the policy and proposes control improvements.

**Time saved (illustrative):** ~25 min saved (30 → 5 min)

## Tips

- Copilot responses vary from run to run. Rehearse each prompt once before the session.
- Always review Copilot's output. The finance judgement stays with you.

