# Copilot for Operations — Demo Prompts

Demo prompts for a Microsoft 365 Copilot session for operations teams, using **Copilot Chat**, **Copilot in Word** and **Copilot in PowerPoint**. All prompts follow one storyline about the fictional company **Contoso Ltd**.

> **Note:** Contoso Ltd, its people, suppliers and all figures are fictional and for training purposes only. Time-saved figures are illustrative estimates.

## Storyline

It is Friday, 11 December 2026 at Contoso Ltd, which runs two distribution centres (North DC and South DC). **Liam Walker, Operations Manager**, has just come out of the monthly ops review. Supplier on-time delivery is 92.4% overall, but Fabrikam Components is at 78.0% against a 95% SLA. November had 54 hours of downtime, a pallet fell from the racking and cartons ran out mid-month. Olivia Martin, the COO, wants a recovery plan and a COO deck by Tuesday 15 December, and three new shift supervisors start on 4 January ahead of peak season. Liam analyses in Copilot Chat, writes in Word and presents in PowerPoint.

## Sample files

Upload these to OneDrive and reference them with `/` in Copilot.

| File | What's in it |
|---|---|
| `Contoso_Ops_Performance_Nov2026.xlsx` | Sheets: `Supplier_Performance`, `Inventory`, `Incident_Log`, `ReadMe` |
| `Contoso_Ops_Review_Notes_Dec2026.docx` | Rough notes from the ops review meeting |
| `Contoso_Supplier_and_Incident_Escalation_SOP.docx` | 10-section supplier and incident escalation SOP |
| `Contoso_Ops_Recovery_Plan_Dec2026.docx` | Created live in prompt W1; used by W4 and P1–P3 |

## Prompt index

| # | App | Prompt | Level | Time saved |
|---|---|---|---|---|
| [C1](#c1--get-an-operations-snapshot-in-seconds) | Copilot Chat | Get an operations snapshot in seconds | Intermediate | 40 min |
| [C2](#c2--find-the-real-causes-of-downtime) | Copilot Chat | Find the real causes of downtime | Intermediate | 55 min |
| [C3](#c3--ask-the-sop-an-out-of-hours-question) | Copilot Chat | Ask the SOP an out-of-hours question | Beginner | 17 min |
| [C4](#c4--fact-check-the-meeting-notes-against-the-data) | Copilot Chat | Fact-check the meeting notes against the data | Advanced | 34 min |
| [C5](#c5--check-the-data-against-the-sop-rules) | Copilot Chat | Check the data against the SOP rules | Advanced | 26 min |
| [W1](#w1--draft-the-recovery-plan-from-rough-notes) | Word | Draft the recovery plan from rough notes | Intermediate | 105 min |
| [W2](#w2--turn-the-notes-into-an-action-tracker) | Word | Turn the notes into an action tracker | Beginner | 22 min |
| [W3](#w3--draft-the-supplier-improvement-notice) | Word | Draft the supplier improvement notice | Intermediate | 52 min |
| [W4](#w4--rewrite-as-a-shift-briefing) | Word | Rewrite as a shift briefing | Beginner | 26 min |
| [W5](#w5--review-the-sop-for-gaps-and-contradictions) | Word | Review the SOP for gaps and contradictions | Advanced | 37 min |
| [P1](#p1--turn-the-recovery-plan-into-a-coo-deck) | PowerPoint | Turn the recovery plan into a COO deck | Intermediate | 105 min |
| [P2](#p2--add-a-supplier-scorecard-slide) | PowerPoint | Add a supplier scorecard slide | Beginner | 17 min |
| [P3](#p3--rehearse-with-speaker-notes-and-a-summary) | PowerPoint | Rehearse with speaker notes and a summary | Beginner | 26 min |
| [P4](#p4--build-the-new-shift-supervisor-briefing-deck) | PowerPoint | Build the new shift supervisor briefing deck | Intermediate | 78 min |

## Copilot Chat prompts

Run these in Microsoft 365 Copilot Chat. Type `/` to attach the files named in each prompt.

### C1 — Get an operations snapshot in seconds

**Level:** Intermediate  
**Files:** Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** supplier OTD, inventory, analytics

```text
/Contoso_Ops_Performance_Nov2026.xlsx
I'm the Operations Manager at Contoso. Using the Supplier_Performance and Inventory sheets, give me:
1. Overall on-time delivery (OTD) for November, and a table of suppliers ranked by OTD with their SLA, gap to SLA and October OTD.
2. Which suppliers missed their SLA in both October and November.
3. Which SKUs are below their reorder point, with days of cover.
4. Three questions to ask Procurement before Tuesday's COO review.
Keep it short — this is for the COO.
```

**Aha moment:** Copilot shows that Fabrikam Components is at 78.0% against a 95% SLA, and that Litware Packaging has also missed its SLA two months running. It also lists the 3 SKUs below their reorder point — no pivot table needed.

**Time saved (illustrative):** ~40 min (45 → 5 min)

### C2 — Find the real causes of downtime

**Level:** Intermediate  
**Files:** Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** downtime, root cause, data quality

```text
/Contoso_Ops_Performance_Nov2026.xlsx
Analyse the Incident_Log sheet.
1. Total November downtime in hours, and downtime by root cause and by site, in a table.
2. How much downtime was linked to Fabrikam Components?
3. Flag any data-quality issues, such as duplicate incident IDs, and show the corrected total.
4. Which incidents are still open, and how old are they?
```

**Aha moment:** It finds 54 hours of real downtime (58 with the duplicate INC-2207 counted twice) and shows that 19.5 hours came from Fabrikam — over a third of the total.

**Time saved (illustrative):** ~55 min (60 → 5 min)

### C3 — Ask the SOP an out-of-hours question

**Level:** Beginner  
**Files:** Contoso_Supplier_and_Incident_Escalation_SOP.docx  
**Tags:** SOP, safety, Q&A

```text
/Contoso_Supplier_and_Incident_Escalation_SOP.docx
It's 23:00 on a Saturday at North DC. A pallet has fallen from the racking and someone has a minor injury.
In 3 bullet points: what severity is this, who must the night supervisor call and how quickly, and when is the written report due? Quote the SOP section for each point. Tell me if the SOP is unclear or contradicts itself.
```

**Aha moment:** An instant, cited answer — and Copilot spots two problems: the SOP lists no night or weekend contact, and it says the report is due in 24 hours in one section and 48 hours in another.

**Time saved (illustrative):** ~17 min (20 → 3 min)

### C4 — Fact-check the meeting notes against the data

**Level:** Advanced  
**Files:** Contoso_Ops_Review_Notes_Dec2026.docx + Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** fact-check, data accuracy

```text
/Contoso_Ops_Review_Notes_Dec2026.docx /Contoso_Ops_Performance_Nov2026.xlsx
Cross-check the Ops review notes against the workbook.
1. For every number in the notes, show it beside the figure in the workbook and mark it Correct or Incorrect.
2. List anything important the data shows that the notes don't mention.
3. Write a 3-line correction I can send to the attendees before we build the COO deck.
```

**Aha moment:** The notes say Fabrikam is at about 88% and downtime was about 40 hours. The data says 78.0% and 54 hours. The notes also miss Litware completely. Copilot catches all of it before it reaches the COO.

**Time saved (illustrative):** ~34 min (40 → 6 min)

### C5 — Check the data against the SOP rules

**Level:** Advanced  
**Files:** Contoso_Supplier_and_Incident_Escalation_SOP.docx + Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** compliance, SOP, audit

```text
/Contoso_Supplier_and_Incident_Escalation_SOP.docx /Contoso_Ops_Performance_Nov2026.xlsx
Apply the rules in the SOP to the November data.
1. Which suppliers must receive a Supplier Performance Improvement Notice (section 6)? Which need 100% inbound inspection?
2. Which incidents in the Incident_Log are overdue for their root-cause analysis (section 4)? Assume today is 11 December 2026.
3. Give me a table: Rule, Supplier or Incident, Evidence, Action needed, Owner.
```

**Aha moment:** Copilot applies the SOP like an auditor: both Fabrikam and Litware need a notice, Fabrikam needs 100% inspection (3.8% defects), and both open incidents are past their RCA deadline — including the Severity 1 racking injury from 24 November.

**Time saved (illustrative):** ~26 min (30 → 4 min)

## Word prompts

For W1 and W3, use **Draft with Copilot** on a new blank document and reference files with `/`. For W2, W4 and W5, open the existing file and use the Copilot pane. Save the W1 output as `Contoso_Ops_Recovery_Plan_Dec2026.docx`.

### W1 — Draft the recovery plan from rough notes

**Level:** Intermediate  
**Files:** Contoso_Ops_Review_Notes_Dec2026.docx + Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** draft, recovery plan

```text
Draft a 2-page document from Liam Walker (Ops Manager) to Olivia Martin (COO) titled "November 2026 Operations Recovery Plan".
Use /Contoso_Ops_Review_Notes_Dec2026.docx and /Contoso_Ops_Performance_Nov2026.xlsx.
Sections: Summary (3 bullets), What the data shows (with a table of supplier OTD against SLA), Downtime and root causes, Actions (owner, due date, cost), Risks for January peak, Decisions needed.
Use the figures from the workbook, not the notes. Tone: clear, factual, solution-focused.
```

**Aha moment:** Scrappy bullets become a structured plan with the correct numbers, owners and dates in under a minute. Save it as Contoso_Ops_Recovery_Plan_Dec2026.docx — PowerPoint will use it next.

**Time saved (illustrative):** ~105 min (120 → 15 min)

### W2 — Turn the notes into an action tracker

**Level:** Beginner  
**Files:** Contoso_Ops_Review_Notes_Dec2026.docx  
**Tags:** actions, tables, clean-up

```text
(Open Contoso_Ops_Review_Notes_Dec2026.docx, then in Copilot in Word:)
Pull every action item from this document into a table with columns: #, Action, Owner, Due date, Status (set all to "Open"). Write owners' full names and roles, expand abbreviations and fix typos. Insert the table at the end under the heading "Action Tracker".
```

**Aha moment:** Owners and due dates scattered through the notes become one clean table the team can track.

**Time saved (illustrative):** ~22 min (25 → 3 min)

### W3 — Draft the supplier improvement notice

**Level:** Intermediate  
**Files:** Contoso_Supplier_and_Incident_Escalation_SOP.docx + Contoso_Ops_Performance_Nov2026.xlsx  
**Tags:** supplier, letter, procurement

```text
Using /Contoso_Supplier_and_Incident_Escalation_SOP.docx and the Supplier_Performance and Incident_Log sheets in /Contoso_Ops_Performance_Nov2026.xlsx, draft a formal Supplier Performance Improvement Notice from Noah Young (Procurement Lead) to Fabrikam Components.
Include: the SOP rule that applies (section 6), their October and November OTD against the 95% SLA, their 3.8% defect rate, the incidents they caused and the downtime, what we need from them, and a deadline for a corrective action plan (15 working days from 14 December 2026).
Tone: firm, professional, partnership-focused.
```

**Aha moment:** A formal supplier letter grounded in the contract rule and the real numbers — not written from memory.

**Time saved (illustrative):** ~52 min (60 → 8 min)

### W4 — Rewrite as a shift briefing

**Level:** Beginner  
**Files:** Contoso_Ops_Recovery_Plan_Dec2026.docx  
**Tags:** rewrite, tone, frontline comms

```text
(Open Contoso_Ops_Recovery_Plan_Dec2026.docx, select the Actions section, then:)
Rewrite this as a 2-minute start-of-shift briefing from Sophia King (North DC Manager) to warehouse team leads. Use plain language, short sentences, 150 words at most. Cover what changes this week (racking checks, inbound inspection, maintenance catch-up) and what to report immediately.
```

**Aha moment:** The same facts for the warehouse floor, in words people will actually listen to.

**Time saved (illustrative):** ~26 min (30 → 4 min)

### W5 — Review the SOP for gaps and contradictions

**Level:** Advanced  
**Files:** Contoso_Supplier_and_Incident_Escalation_SOP.docx  
**Tags:** SOP review, compliance

```text
(Open Contoso_Supplier_and_Incident_Escalation_SOP.docx, then in Copilot in Word:)
Act as an operations compliance reviewer.
1. List any contradictions between sections, with section numbers.
2. List situations the SOP doesn't cover (for example shifts, sites or times of day).
3. Flag wording that's unclear or hard to enforce.
4. Suggest redline wording for the top 3 fixes.
Then summarise the SOP as a one-page "Escalation at a Glance" card for shift supervisors: 8 bullets at most, with timelines in bold.
```

**Aha moment:** Copilot finds the 24-hour vs 48-hour contradiction and notices there's no night or weekend escalation contact — exactly what the team couldn't answer in the meeting.

**Time saved (illustrative):** ~37 min (45 → 8 min)

## PowerPoint prompts

Save `Contoso_Ops_Recovery_Plan_Dec2026.docx` to OneDrive first. Use **Copilot → Create a presentation from a file** for P1 and P4. Run P2 and P3 in the Copilot pane on the deck P1 created.

### P1 — Turn the recovery plan into a COO deck

**Level:** Intermediate  
**Files:** Contoso_Ops_Recovery_Plan_Dec2026.docx  
**Tags:** deck, leadership, storytelling

```text
(In PowerPoint, choose Copilot → Create a presentation from a file.)
Create a 7-slide presentation for the COO review from /Contoso_Ops_Recovery_Plan_Dec2026.docx.
Slides: title, November in one number, supplier performance, downtime and root causes, our recovery actions, cost and timeline, decisions needed.
Keep each slide to 4 bullets or fewer, and add speaker notes.
```

**Aha moment:** A leadership-ready draft deck in about a minute — from a plan that didn't exist this morning.

**Time saved (illustrative):** ~105 min (120 → 15 min)

### P2 — Add a supplier scorecard slide

**Level:** Beginner  
**Files:** Contoso_Ops_Recovery_Plan_Dec2026.docx  
**Tags:** slides, scorecard, tables

```text
Add a slide after "Supplier performance" titled "Supplier on-time delivery vs SLA, November 2026". Show a table with Woodgrove Plastics 98.2%, Proseware Electronics 97.3%, Northwind Traders 96.7%, Tailspin Logistics 96.7%, Wingtip Metals 96.7%, Adventure Works Parts 94.4%, Litware Packaging 87.5% and Fabrikam Components 78.0%, with each supplier's SLA beside it. Highlight the suppliers below SLA.
```

**Aha moment:** New slides on demand, without leaving the deck or rebuilding a layout.

**Time saved (illustrative):** ~17 min (20 → 3 min)

### P3 — Rehearse with speaker notes and a summary

**Level:** Beginner  
**Files:** Contoso_Ops_Recovery_Plan_Dec2026.docx  
**Tags:** speaker notes, summary

```text
1. Rewrite the speaker notes for every slide so I can present this deck in 8 minutes. Use a confident, conversational tone and give each slide a strong opening line.
2. Then summarise this presentation in 5 bullets I can paste into the meeting invite as a pre-read.
```

**Aha moment:** Copilot becomes your presentation coach: tight speaker notes and a pre-read in one go.

**Time saved (illustrative):** ~26 min (30 → 4 min)

### P4 — Build the new shift supervisor briefing deck

**Level:** Intermediate  
**Files:** Contoso_Supplier_and_Incident_Escalation_SOP.docx  
**Tags:** onboarding, safety, SOP

```text
Create a presentation from /Contoso_Supplier_and_Incident_Escalation_SOP.docx for 3 new shift supervisors starting on 4 January 2027, ahead of the January peak.
Make it 8 slides, practical and visual: severity levels, who to call and when, reporting timelines, safety and racking rules, supplier issues at goods-in, preventive maintenance, and what to do out of hours.
Use simple language and suggest an image or icon for each slide.
```

**Aha moment:** The dense SOP becomes a practical briefing deck. Sophia's action from the meeting is done — and the out-of-hours slide shows the gap the SOP still needs to fix.

**Time saved (illustrative):** ~78 min (90 → 12 min)

## Tips

- Copilot responses vary from run to run. Rehearse each prompt once before the session.
- Always check Copilot's numbers against the source before sharing — prompts C2 and C4 show why.
- Keep a saved copy of `Contoso_Ops_Recovery_Plan_Dec2026.docx` as a fallback for the PowerPoint demos.
