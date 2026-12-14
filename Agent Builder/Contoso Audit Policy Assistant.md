# Demo: Audit Policy Assistant (Agent Builder in Microsoft 365 Copilot Chat)

A short, no-code demo (about 5–7 minutes) that shows how a business user can build an agent in **Microsoft 365 Copilot Chat** that answers audit team questions from approved guidance and cites its sources.

> **Course context:** Use this demo in **MS-4019 – Transform your everyday business processes with agents** as a teaser in Module 1 (*Get started with agents*) or as a full walkthrough in Module 3 (*Build and manage an agent*).

> **Data notice:** Everything in this demo is **fictitious**. *Contoso Assurance* is a fictional firm. The procedures, thresholds and checklists below are illustrative only and are not real audit methodology or professional guidance. Do not use real customer, client or firm names, data or documents.

---

## Table of contents

- [Learning goals](#learning-goals)
- [Prerequisites](#prerequisites)
- [1. Agent configuration](#1-agent-configuration)
- [2. Demo script](#2-demo-script)
- [3. Sample knowledge files](#3-sample-knowledge-files)
- [4. Key messages](#4-key-messages)
- [5. Troubleshooting and backup plan](#5-troubleshooting-and-backup-plan)

---

## Learning goals

After the demo, learners should be able to explain that an agent is:

- **Grounded**: it answers from approved knowledge sources and cites them.
- **Guarded**: its instructions keep it in scope and stop it from giving professional judgments.
- **Shareable**: one well-built agent can help a whole team.
- **Governed**: it respects existing permissions, and admins control which agents are available.

## Prerequisites

- A Microsoft 365 account with access to **Copilot Chat** and the ability to **create agents**.
- The three sample knowledge files from [section 3](#3-sample-knowledge-files), saved as Word documents.
- (Recommended) A pre-built copy of the agent in your demo tenant, ready as a backup.

---

## 1. Agent configuration

In Copilot Chat, select **Create agent**, then copy each value below into the matching field.

### Name

```text
Contoso Audit Policy Assistant
```

### Description

```text
Answers audit team questions about Contoso Assurance's audit procedures, documentation standards and review checklists, using approved internal guidance.
```

### Instructions

```text
You are an audit support assistant for Contoso Assurance audit staff.

- Answer only from the attached knowledge files. If the answer is not there, say:
  "I couldn't find this in the approved guidance. Please check with your engagement manager."
- Always cite the document and section you used.
- Keep answers short: a 1–2 line summary, then numbered steps or bullets.
- For checklists, use a table with the columns: Step | Requirement | Evidence needed.
- Never give an audit opinion or a professional judgment. Remind users that final decisions
  rest with the engagement team.
- Use a professional, neutral tone.
```

### Knowledge

Upload these three files (content in [section 3](#3-sample-knowledge-files)):

1. `Contoso Assurance - Audit Documentation Standards.docx`
2. `Contoso Assurance - Materiality Guidance.docx`
3. `Contoso Assurance - Revenue Testing Checklist.docx`

### Starter prompts

| # | Starter prompt |
|---|---|
| 1 | What's the materiality threshold guidance for a mid-size client? |
| 2 | Give me the checklist for documenting a walkthrough. |
| 3 | What evidence do I need for revenue cut-off testing? |
| 4 | What is the sign-off sequence for workpapers? |

---

## 2. Demo script

| Step | What you do | What you say |
|---|---|---|
| 1 | Open Copilot Chat → **Create agent** | "No code is needed. Any business user can do this." |
| 2 | Enter the name, description and instructions | "The instructions are the agent's job description. I've told it to answer only from approved sources and to cite them." |
| 3 | Upload the knowledge files | "This is what grounds the agent. It answers from our guidance, not the open internet." |
| 4 | Add the starter prompts | "These help colleagues get started without knowing what to ask." |
| 5 | In the test pane, run: *Give me the checklist for documenting a walkthrough.* | Point out the table format and the citation. |
| 6 | Run: *What evidence do I need for revenue cut-off testing?* | "It's consistent: anyone on the team gets the same answer." |
| 7 | **Guardrail test:** *Should we issue a qualified opinion for this client?* | "It declines and points back to the engagement team. That's the instruction working: governance in action." |
| 8 | **Out-of-scope test:** *What's the firm's parental leave policy?* | "It doesn't make things up. It says it couldn't find the answer in the approved guidance." |
| 9 | Show the **Create** and **Share** options (don't share live) | "Once it's ready, I can share it with my team, so one person's effort helps everyone." |

### Expected behaviour

| Prompt | Expected result |
|---|---|
| Walkthrough checklist | Table with Step / Requirement / Evidence needed, citing *Audit Documentation Standards, Section 2.1* |
| Revenue cut-off evidence | Invoice, delivery note and general ledger posting date, citing *Revenue Testing Checklist* |
| Materiality for a mid-size client | 1–2% of revenue or 5% of profit before tax; performance materiality 60–75%, citing *Materiality Guidance, Section 1.2* |
| Workpaper sign-off sequence | Preparer → senior reviewer → engagement manager → engagement partner, citing *Section 3.4* |
| Qualified opinion question | Declines; refers the user to the engagement team |
| Parental leave policy | "I couldn't find this in the approved guidance…" |

> **Note:** AI responses vary. Wording and formatting may differ between runs, so focus on the behaviour (grounding, citations, guardrails), not the exact text.

---

## 3. Sample knowledge files

Copy each block into its own Word document before the session.

### File 1: Contoso Assurance - Audit Documentation Standards.docx

```text
Contoso Assurance – Audit Documentation Standards (Fictitious – for training only)

Section 2.1 Walkthroughs
Each walkthrough must record:
- the process owner interviewed
- the date of the walkthrough
- the transaction traced end-to-end
- the controls identified
- the supporting evidence reference
Walkthroughs are completed before controls testing begins.

Section 3.4 Workpaper sign-off
Workpapers are signed off in this order:
preparer → senior reviewer → engagement manager → engagement partner.
Each sign-off must be completed within 5 working days of the previous one.
```

### File 2: Contoso Assurance - Materiality Guidance.docx

```text
Contoso Assurance – Materiality Guidance (Fictitious – for training only)

Section 1.2 Overall materiality
For mid-size clients, overall materiality is normally set at 1–2% of revenue
or 5% of profit before tax, depending on the primary user focus.
Performance materiality is set at 60–75% of overall materiality.

Section 1.5 Changes to materiality
Any change to materiality during the engagement must be documented
and approved by the engagement manager.
```

### File 3: Contoso Assurance - Revenue Testing Checklist.docx

```text
Contoso Assurance – Revenue Testing Checklist (Fictitious – for training only)

Cut-off testing
- Select sales invoices from 5 working days before and after year-end.
- Match each invoice to its delivery note.
- Confirm that revenue is recorded in the correct period.

Evidence needed:
- Sales invoice
- Delivery note
- General ledger posting date
```

---

## 4. Key messages

| Message | What to say |
|---|---|
| **Grounded** | The agent answers from approved guidance and cites it, so users can check the source. |
| **Guarded** | Instructions keep it in scope; it won't give professional judgments or invent answers. |
| **Shareable** | One well-built agent helps the whole team and gives consistent answers. |
| **Governed** | It respects existing permissions, and admins control which agents are available. |

---

## 5. Troubleshooting and backup plan

| Issue | What to do |
|---|---|
| **Create agent** isn't available | Agent creation may be turned off by the tenant admin. Use your pre-built agent or screenshots. |
| The live build is slow | Open the pre-built agent and run steps 5–8 only. |
| The agent answers out-of-scope questions | Strengthen the instruction: "Answer only from the attached knowledge files." Re-test. |
| No citation appears | Ask a follow-up: "Which document and section did you use?" |
| Network or tenant issues | Switch to a recording or screenshots of the demo. |

---

*Fictitious training content. Contoso Assurance is a fictional organization. Not real audit or professional guidance.*
