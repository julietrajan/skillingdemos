# Copilot for HR — Demo Prompts

Demo prompts for a Microsoft 365 Copilot session for HR teams, using **Copilot Chat**, **Copilot in Word** and **Copilot in PowerPoint**. All prompts follow one storyline about the fictional company **Contoso Ltd**.

> **Note:** Contoso Ltd, its people and all figures are fictional and for training purposes only. Exit interview data is anonymised. Time-saved figures are illustrative estimates.

## Storyline

It is Friday, 11 December 2026 at Contoso Ltd (800 employees). **Emma Clark, HR Business Partner**, has just come out of the HR leadership sync. Attrition is 14.4% year to date, but Customer Support is at 23.9% and its engagement score has fallen 9 points. Grace Miller, the CHRO, wants a retention plan and a leadership deck by Tuesday 15 December. Managers keep asking about the hybrid policy, and 25 new joiners start on 4 January. Emma analyses in Copilot Chat, writes in Word and presents in PowerPoint.

## Sample files

Upload these to OneDrive and reference them with `/` in Copilot.

| File | What's in it |
|---|---|
| `Contoso_HR_Workforce_Q4_2026.xlsx` | Sheets: `Headcount_Attrition`, `Engagement_Survey`, `Exit_Interviews`, `ReadMe` |
| `Contoso_HR_Leadership_Sync_Notes_Dec2026.docx` | Rough notes from the HR leadership sync |
| `Contoso_Hybrid_Work_Policy.docx` | 11-section hybrid work policy |
| `Contoso_CS_Retention_Plan_Dec2026.docx` | Created live in prompt W1; used by W4 and P1–P3 |

## Prompt index

| # | App | Prompt | Level | Time saved |
|---|---|---|---|---|
| [C1](#c1--get-a-workforce-snapshot-in-seconds) | Copilot Chat | Get a workforce snapshot in seconds | Intermediate | 40 min |
| [C2](#c2--find-the-themes-in-exit-interviews) | Copilot Chat | Find the themes in exit interviews | Intermediate | 55 min |
| [C3](#c3--answer-an-employees-policy-question) | Copilot Chat | Answer an employee's policy question | Beginner | 17 min |
| [C4](#c4--fact-check-the-meeting-notes-against-the-data) | Copilot Chat | Fact-check the meeting notes against the data | Advanced | 34 min |
| [C5](#c5--compare-exit-feedback-with-the-policy) | Copilot Chat | Compare exit feedback with the policy | Advanced | 26 min |
| [W1](#w1--draft-the-retention-plan-from-rough-notes) | Word | Draft the retention plan from rough notes | Intermediate | 105 min |
| [W2](#w2--turn-the-notes-into-an-action-tracker) | Word | Turn the notes into an action tracker | Beginner | 22 min |
| [W3](#w3--write-a-manager-faq-for-the-hybrid-policy) | Word | Write a manager FAQ for the hybrid policy | Intermediate | 52 min |
| [W4](#w4--rewrite-for-the-customer-support-team) | Word | Rewrite for the Customer Support team | Beginner | 26 min |
| [W5](#w5--review-the-policy-for-gaps-and-contradictions) | Word | Review the policy for gaps and contradictions | Advanced | 37 min |
| [P1](#p1--turn-the-retention-plan-into-a-leadership-deck) | PowerPoint | Turn the retention plan into a leadership deck | Intermediate | 105 min |
| [P2](#p2--add-a-data-slide) | PowerPoint | Add a data slide | Beginner | 17 min |
| [P3](#p3--rehearse-with-speaker-notes-and-a-summary) | PowerPoint | Rehearse with speaker notes and a summary | Beginner | 26 min |
| [P4](#p4--build-the-new-joiner-onboarding-deck) | PowerPoint | Build the new joiner onboarding deck | Intermediate | 78 min |

## Copilot Chat prompts

Run these in Microsoft 365 Copilot Chat. Type `/` to attach the files named in each prompt.

### C1 — Get a workforce snapshot in seconds

**Level:** Intermediate  
**Files:** Contoso_HR_Workforce_Q4_2026.xlsx  
**Tags:** attrition, workforce analytics

```text
/Contoso_HR_Workforce_Q4_2026.xlsx
I'm the HR Business Partner at Contoso. Using the Headcount_Attrition sheet, give me:
1. Total headcount, leavers YTD and overall attrition %, and what share of leavers were voluntary.
2. A table of all departments ranked by attrition %, with Headcount, Leavers, Attrition %, Open Roles and Engagement Change.
3. The 2 departments I should worry about most, and why.
4. Three questions to ask department heads before next Tuesday's leadership meeting.
Keep it short — this is for the CHRO.
```

**Aha moment:** Copilot spots that Customer Support's attrition (23.9%) is far above the company's 14.4%, and that its engagement score dropped 9 points — no pivot table needed.

**Time saved (illustrative):** ~40 min (45 → 5 min)

### C2 — Find the themes in exit interviews

**Level:** Intermediate  
**Files:** Contoso_HR_Workforce_Q4_2026.xlsx  
**Tags:** exit interviews, themes, data quality

```text
/Contoso_HR_Workforce_Q4_2026.xlsx
Analyse the Exit_Interviews sheet.
1. Group leavers by Primary Reason and show a count per reason, overall and for Customer Support only.
2. Summarise the top 3 themes in plain language, with one short anonymised quote for each (use Exit ID, never a name).
3. Flag any data-quality issues, such as duplicate rows.
4. Suggest one retention action per theme.
```

**Aha moment:** It finds that workload and shift patterns drive Customer Support exits, and it flags that EX-109 appears twice — a data-quality error a manual count would miss.

**Time saved (illustrative):** ~55 min (60 → 5 min)

### C3 — Answer an employee's policy question

**Level:** Beginner  
**Files:** Contoso_Hybrid_Work_Policy.docx  
**Tags:** policy, Q&A, self-service

```text
/Contoso_Hybrid_Work_Policy.docx
An employee asks: "Can I work from my home town for 25 working days next year, and also work from abroad for 2 weeks?"
Answer in 3 bullet points: what the policy allows, what approvals they need and how far in advance. Quote the policy section for each point. If the policy contradicts itself, tell me.
```

**Aha moment:** An instant, cited answer — and Copilot notices that section 5 says 20 days but section 8 says 30 days. The policy itself needs fixing.

**Time saved (illustrative):** ~17 min (20 → 3 min)

### C4 — Fact-check the meeting notes against the data

**Level:** Advanced  
**Files:** Contoso_HR_Leadership_Sync_Notes_Dec2026.docx + Contoso_HR_Workforce_Q4_2026.xlsx  
**Tags:** fact-check, data accuracy

```text
/Contoso_HR_Leadership_Sync_Notes_Dec2026.docx /Contoso_HR_Workforce_Q4_2026.xlsx
Cross-check the HR leadership sync notes against the workbook.
1. For every number in the notes, show it beside the figure in the workbook and mark it Correct or Incorrect.
2. List anything the data shows that the notes don't mention.
3. Write a 3-line correction I can send to the meeting attendees before we build the leadership deck.
```

**Aha moment:** The notes say Customer Support attrition is about 18% and Engineering time-to-fill is 45 days. The data says 23.9% and 68 days. Copilot catches both before they reach the leadership team.

**Time saved (illustrative):** ~34 min (40 → 6 min)

### C5 — Compare exit feedback with the policy

**Level:** Advanced  
**Files:** Contoso_Hybrid_Work_Policy.docx + Contoso_HR_Workforce_Q4_2026.xlsx  
**Tags:** compliance, policy, root cause

```text
/Contoso_Hybrid_Work_Policy.docx /Contoso_HR_Workforce_Q4_2026.xlsx
Compare the Exit_Interviews comments about rotas and weekend shifts with section 9 (Shift-based teams) of the Hybrid Work Policy.
1. Which comments suggest the policy is not being followed? Show Exit ID, comment and the policy rule.
2. Is this a policy problem or a compliance problem?
3. Recommend two controls the Customer Support Director could put in place in January.
```

**Aha moment:** Exits mention rotas published one week ahead and three weekend shifts a month, but the policy says four weeks' notice and no more than two. This is a compliance problem, not a policy gap.

**Time saved (illustrative):** ~26 min (30 → 4 min)

## Word prompts

For W1 and W3, use **Draft with Copilot** on a new blank document and reference files with `/`. For W2, W4 and W5, open the existing file and use the Copilot pane. Save the W1 output as `Contoso_CS_Retention_Plan_Dec2026.docx`.

### W1 — Draft the retention plan from rough notes

**Level:** Intermediate  
**Files:** Contoso_HR_Leadership_Sync_Notes_Dec2026.docx + Contoso_HR_Workforce_Q4_2026.xlsx  
**Tags:** draft, retention, plan

```text
Draft a 2-page document from Emma Clark (HR Business Partner) to Grace Miller (CHRO) titled "Customer Support Retention Plan — December 2026".
Use /Contoso_HR_Leadership_Sync_Notes_Dec2026.docx and /Contoso_HR_Workforce_Q4_2026.xlsx.
Sections: Summary (3 bullets), What the data shows (with a table of attrition and engagement by department), Why people are leaving, Actions (owner, due date, cost), Risks, Ask from leadership.
Use the figures from the workbook, not the notes. Tone: clear, factual, empathetic.
```

**Aha moment:** Scrappy bullets become a structured plan with the correct numbers, owners and dates in under a minute. Save it as Contoso_CS_Retention_Plan_Dec2026.docx — PowerPoint will use it next.

**Time saved (illustrative):** ~105 min (120 → 15 min)

### W2 — Turn the notes into an action tracker

**Level:** Beginner  
**Files:** Contoso_HR_Leadership_Sync_Notes_Dec2026.docx  
**Tags:** actions, tables, clean-up

```text
(Open Contoso_HR_Leadership_Sync_Notes_Dec2026.docx, then in Copilot in Word:)
Pull every action item from this document into a table with columns: #, Action, Owner, Due date, Status (set all to "Open"). Write owners' full names and roles, expand abbreviations and fix typos. Insert the table at the end under the heading "Action Tracker".
```

**Aha moment:** Owners and due dates scattered through the notes become one clean table the team can track.

**Time saved (illustrative):** ~22 min (25 → 3 min)

### W3 — Write a manager FAQ for the hybrid policy

**Level:** Intermediate  
**Files:** Contoso_Hybrid_Work_Policy.docx  
**Tags:** FAQ, managers, policy

```text
Using /Contoso_Hybrid_Work_Policy.docx, draft a "Hybrid Work — Manager FAQ" with 10 questions managers actually ask (for example anchor days, remote exceptions, working abroad, shift rotas, right to disconnect).
Give each answer in no more than 3 sentences, with the policy section in brackets. Add a short "When to call your HRBP" box at the end.
```

**Aha moment:** A whole FAQ drafted from the policy, with every answer traced back to a section. Emma's action from the meeting is done.

**Time saved (illustrative):** ~52 min (60 → 8 min)

### W4 — Rewrite for the Customer Support team

**Level:** Beginner  
**Files:** Contoso_CS_Retention_Plan_Dec2026.docx  
**Tags:** rewrite, tone, employee comms

```text
(Open Contoso_CS_Retention_Plan_Dec2026.docx, select the Actions section, then:)
Rewrite this as a warm message from Frank Harris (Customer Support Director) to his team. Use plain language, no HR jargon, 150 words at most. Thank them, say what will change in January (rotas, weekend shifts, manager 1:1s, career paths) and invite their feedback.
```

**Aha moment:** The same facts for a new audience, with the right tone. HR stops rewriting the same message three times.

**Time saved (illustrative):** ~26 min (30 → 4 min)

### W5 — Review the policy for gaps and contradictions

**Level:** Advanced  
**Files:** Contoso_Hybrid_Work_Policy.docx  
**Tags:** policy review, compliance

```text
(Open Contoso_Hybrid_Work_Policy.docx, then in Copilot in Word:)
Act as an HR policy reviewer.
1. List any contradictions between sections, with section numbers.
2. List groups of employees or situations the policy doesn't cover.
3. Flag wording that's unclear or hard to enforce.
4. Suggest redline wording for the top 3 fixes.
Then summarise the policy as a one-page "Hybrid Work at a Glance" guide for employees: 8 bullets at most, with numbers in bold.
```

**Aha moment:** Copilot finds the 20-days vs 30-days contradiction and notices that part-time employees are never mentioned. A policy review in minutes.

**Time saved (illustrative):** ~37 min (45 → 8 min)

## PowerPoint prompts

Save `Contoso_CS_Retention_Plan_Dec2026.docx` to OneDrive first. Use **Copilot → Create a presentation from a file** for P1 and P4. Run P2 and P3 in the Copilot pane on the deck P1 created.

### P1 — Turn the retention plan into a leadership deck

**Level:** Intermediate  
**Files:** Contoso_CS_Retention_Plan_Dec2026.docx  
**Tags:** deck, leadership, storytelling

```text
(In PowerPoint, choose Copilot → Create a presentation from a file.)
Create a 7-slide presentation for the Executive Leadership Team from /Contoso_CS_Retention_Plan_Dec2026.docx.
Slides: title, the problem in one number, what the data shows, why people are leaving, our 4 actions, cost and timeline, decision needed.
Keep each slide to 4 bullets or fewer, and add speaker notes.
```

**Aha moment:** A board-ready draft deck in about a minute — from a plan that didn't exist this morning.

**Time saved (illustrative):** ~105 min (120 → 15 min)

### P2 — Add a data slide

**Level:** Beginner  
**Files:** Contoso_CS_Retention_Plan_Dec2026.docx  
**Tags:** slides, data, tables

```text
Add a slide after "What the data shows" titled "Attrition by department, 2026 YTD". Show a table with Customer Support 23.9%, Sales 15.8%, Operations 11.6%, Marketing 11.1%, Engineering 10.8%, Product 10.3%, HR 9.1% and Finance 7.5%, and the company average of 14.4%. Highlight Customer Support.
```

**Aha moment:** New slides on demand, without leaving the deck or rebuilding a layout.

**Time saved (illustrative):** ~17 min (20 → 3 min)

### P3 — Rehearse with speaker notes and a summary

**Level:** Beginner  
**Files:** Contoso_CS_Retention_Plan_Dec2026.docx  
**Tags:** speaker notes, summary

```text
1. Rewrite the speaker notes for every slide so I can present this deck in 8 minutes. Use a conversational tone and give each slide a strong opening line.
2. Then summarise this presentation in 5 bullets I can paste into the meeting invite.
```

**Aha moment:** Copilot becomes your presentation coach: tight speaker notes and a pre-read in one go.

**Time saved (illustrative):** ~26 min (30 → 4 min)

### P4 — Build the new joiner onboarding deck

**Level:** Intermediate  
**Files:** Contoso_Hybrid_Work_Policy.docx  
**Tags:** onboarding, policy, new joiners

```text
Create a presentation from /Contoso_Hybrid_Work_Policy.docx for 25 new joiners starting on 4 January 2027 in Customer Support and Engineering.
Make it 8 slides, friendly and welcoming: how we work, anchor days, core hours, the right to disconnect, shift-team rules, equipment allowances, who to ask for help.
Use simple language and suggest an image for each slide.
```

**Aha moment:** The dense policy becomes a friendly onboarding deck. Hannah's refresh action from the meeting is done.

**Time saved (illustrative):** ~78 min (90 → 12 min)

## Responsible use with people data

- Use anonymised data only. Copilot only sees files you have permission to see.
- Copilot supports HR decisions; it doesn't make them. Never use it to rate or rank individual employees.
- Always check Copilot's numbers against the source before sharing.

## Tips

- Copilot responses vary from run to run. Rehearse each prompt once before the session.
- Keep a saved copy of `Contoso_CS_Retention_Plan_Dec2026.docx` as a fallback for the PowerPoint demos.
