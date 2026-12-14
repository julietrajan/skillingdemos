# Copilot in Word Demo: Rough Notes to a Consulting Proposal

**Scenario:** Finance Process Modernization at Contoso Financial Services (fictional)  
**Audience:** Consulting, finance, audit, and business transformation professionals  
**Goal:** Demonstrate how Copilot in Word can transform unstructured discovery notes into a professional proposal and then identify questions requiring client validation.

> **Demo disclaimer:** Contoso Financial Services, the meeting, figures, requirements, and proposed activities in this exercise are fictional. Do not present any estimate or benefit as a verified client fact.

## Demo preparation

1. Open a blank document in Microsoft Word with Copilot available.
2. Copy the rough notes below into the document. Keep their informal formatting to make the before-and-after comparison obvious.
3. Open Copilot in Word and run **Prompt 1**.
4. Review the generated proposal and keep or insert it into the document as appropriate for your Word experience.
5. Run **Prompt 2** to identify missing information and questions for client validation.
6. Optionally run **Prompt 3** to prepare a short proposal-readiness checklist.

## Sample asset: Rough discovery meeting notes

Copy this block into Word before running the first prompt.

```text
Client: Contoso Financial Services (fictional)
Project: Finance Process Modernization
Meeting: Initial client discovery discussion

Current situation:
- Finance team doing too much manual work
- Invoice processing takes too long
- Around 5,000 invoices processed every month
- Many invoices received through email
- Staff manually enter details into finance system
- Duplicate invoices sometimes identified late
- Approval process involves too many email exchanges
- Month-end reporting takes around 5 working days
- Different teams maintain separate Excel trackers

What client wants:
- Reduce manual invoice processing
- Improve accuracy
- Identify duplicate invoices earlier
- Automate approval workflows
- Improve financial reporting
- Explore AI and automation opportunities

Ideas discussed:
- Use AI for invoice data extraction
- Automated invoice validation
- Duplicate invoice detection
- Approval workflow automation
- Centralized reporting dashboard
- Human review for high-risk transactions

Possible benefits:
- Faster invoice processing
- Less manual data entry
- Better visibility
- Improved financial controls
- Reduced processing errors

Concerns:
- Data security
- Integration with existing finance system
- Employee adoption
- Accuracy of AI-generated results
- Implementation cost

Possible approach:
Phase 1: Assess current processes
Phase 2: Pilot invoice automation
Phase 3: Expand automation
Phase 4: Optimize and monitor

Timeline:
Client wants initial pilot within 3 months.
Full rollout timeline not decided.

Next steps:
- Prepare consulting proposal
- Identify pilot scope
- Discuss with finance leadership
- Estimate implementation effort
- Agree success measures
```

## Prompt 1: Convert rough notes into a professional consulting proposal

**Demonstrates:** Drafting, structuring, expanding, and presenting rough business notes as a client-facing Word document.

```text
Transform the rough client discovery meeting notes in this document into a professional consulting proposal.

Client: Contoso Financial Services (fictional)
Project: Finance Process Modernization

Create a well-structured proposal with these sections:
1. Executive Summary: current challenges, recommended approach, potential value.
2. Current Business Challenges: manual invoice handling, approvals, reporting delays, and control gaps.
3. Proposed Solution: AI-assisted invoice extraction, automated validation, potential duplicate detection, approval workflow automation, and centralized reporting.
4. Scope of Engagement: proposed activities and deliverables.
5. Implementation Roadmap: phases, activities, and indicative timelines in a table.
6. Expected Business Benefits: efficiency, accuracy, controls, and visibility.
7. Risks and Mitigation Strategies: security, integration, AI accuracy, adoption, and cost.
8. Recommended Next Steps.

Formatting:
- Use a professional consulting proposal style with clear Heading 1 and Heading 2 sections.
- Use concise, executive-friendly language and bullets where appropriate.
- Convert the implementation roadmap into a table.
- Preserve the original figures: approximately 5,000 invoices per month, around 5 working days for month-end reporting, and a desired pilot within 3 months.
- Do not invent financial savings, approved budgets, named owners, technical integrations, or committed rollout dates.
- Clearly distinguish client-stated needs, proposed ideas, assumptions, and unresolved questions.

Create the proposal in this Word document. Keep the original discovery notes in an appendix titled "Source Discovery Notes" so I can compare the before and after.
```

## Prompt 2: Identify gaps and client validation questions

**Demonstrates:** Reviewing a draft for missing requirements and producing an actionable table.

```text
Review the consulting proposal in this document and identify what must be clarified before it is presented to the client as an agreed plan.

Focus on:
- Missing business requirements
- Unvalidated assumptions
- Unclear scope and exclusions
- Baseline metrics and success measures
- Data privacy and security requirements
- Integration dependencies
- Financial estimates and approval needs
- Timeline and rollout dependencies

Add a section titled "Open Questions for Client Validation".

Create a table with these columns:
- Area
- Question to ask the client
- Why the answer matters
- Suggested stakeholder or role

Do not invent answers or present suggested stakeholders as confirmed owners.
```

## Prompt 3: Create a proposal-readiness checklist (optional)

**Demonstrates:** Converting a narrative proposal into an operational review checklist.

```text
Based on the current proposal and the open questions, add a section titled "Proposal Readiness Checklist".

Group the checklist under:
- Business scope
- Data and integrations
- Security and compliance
- Pilot design
- Success metrics
- Commercial and governance approvals

Use a Word table with columns for Check, Status, and Evidence Needed.
Set Status to "Not yet verified" unless the document explicitly provides sufficient evidence.
Keep each checklist item short and actionable.
```

## What to show during the demo

| Before Copilot | After Copilot |
|---|---|
| Informal discovery notes | Structured consulting proposal |
| Scattered project ideas | Organized recommendations and scope |
| Four rough phase names | Roadmap table with indicative activities |
| Broad concerns | Risk and mitigation section |
| Unanswered questions mixed into notes | Client validation question table |
| No review checklist | Proposal-readiness checklist |

## Presenter talk track

"In a consulting engagement, the first discovery meeting often produces rough notes rather than a polished document. Instead of manually reorganizing everything, I can ask Copilot in Word to turn those notes into a structured proposal. Then I can ask it to identify assumptions and open questions before we share the proposal with the client. Notice that the final proposal still needs professional review: Copilot helps prepare the draft, but it does not validate the client's facts or approve the plan."

## Expected outcome and validation

- A professional proposal with the requested eight sections.
- A roadmap table and clearly marked assumptions.
- An additional table of questions for client validation.
- No unsupported financial claims or invented client commitments.
- The original notes retained for comparison.

**Practical note:** Copilot editing and direct insertion behavior can vary by Word version and licensing. If it returns draft text in chat rather than changing the document, insert the result into Word and continue with the next prompt.


---

## Complete Copilot in Word capability prompt library (20 demos)

The first rough-notes workflow above is a practical way to generate the proposal used by the prompts below. Each prompt is independently copyable on GitHub.

### 1. Create a consulting proposal from scratch

**Setup:** Open a blank Word document.

```text
Create a professional consulting proposal for Contoso Financial Services (fictional) on AI-Powered Finance Process Modernization. Include executive summary, challenges, proposed solution, scope, implementation approach, benefits, risks and mitigation, and next steps. Use Heading 1 and Heading 2 styles, concise professional language, bullets and tables where useful. Clearly label assumptions and illustrative figures; do not invent client commitments.
```

### 2. Format an existing document

**Setup:** Open the generated proposal.

```text
Format this document as a professional client-facing consulting proposal. Apply consistent heading styles, section hierarchy, paragraph spacing, bullet formatting, and professional table formatting. Bold only important information. Preserve all content and meaning. If a formatting operation cannot be applied directly, tell me which Word controls to use.
```

### 3. Convert text into a table

**Setup:** Select the implementation roadmap text.

```text
Convert the selected implementation roadmap into a Word table with columns Phase, Timeline, Key Activities, and Expected Deliverables. Preserve all source information. Use concise wording and a clear table layout. Label any missing timelines or deliverables as To be confirmed rather than inventing them.
```

### 4. Add a table of contents

**Setup:** Use a proposal with multiple headings.

```text
Review the document heading hierarchy and apply appropriate Heading 1 and Heading 2 styles. Insert an automatic, updateable table of contents at the beginning of the document, including all major sections and subsections. If you cannot insert the Word TOC field directly, apply the styles and tell me how to use References > Table of Contents.
```

### 5. Rewrite selected text for a CFO

**Setup:** Select a technical paragraph.

```text
Rewrite the selected paragraph for the CFO of Contoso Financial Services. Focus on financial implications, business value, operational risk, and investment considerations. Remove unnecessary jargon while preserving all facts, figures, and recommendations. Keep it concise and executive-ready.
```

### 6. Add a new section

**Setup:** Open the proposal.

```text
Add a new section titled AI Governance and Responsible Adoption. Cover data privacy, human oversight, reliability, regulatory considerations, accountability, monitoring, and continuous improvement. Align it with the existing proposal. Clearly distinguish recommendations from agreed client requirements.
```

### 7. Review for inconsistencies

**Setup:** Use the generated proposal.

```text
Review this proposal for conflicting timelines or numbers, contradictory recommendations, undefined acronyms, missing assumptions, and repeated content. Return a table with Section, Issue, Evidence, and Suggested Correction. Do not edit the document yet. Do not claim a conflict unless the text supports it.
```

### 8. Generate an executive summary

**Setup:** Use the complete proposal.

```text
Create a one-page executive summary using only this document. Cover business problem, proposed solution, potential benefits, key risks, implementation timeline, and decisions required. Insert it after the title if supported. Clearly label assumptions and unverified benefits.
```

### 9. Create an action tracker

**Setup:** Use the next steps and roadmap sections.

```text
Extract recommended actions and next steps from this document. Create a Word table with Action Item, Suggested Owner, Priority, Target Timeline, and Status. Use To be confirmed for owners and dates not supplied. Add it under a section titled Implementation Action Tracker.
```

### 10. Add review comments

**Setup:** Use the draft proposal.

```text
Review the proposal as a quality assurance reviewer. Identify passages with missing evidence, unclear assumptions, broad recommendations, unvalidated financial benefits, or incomplete implementation risks. Add specific, actionable Word review comments at the relevant passages if supported; otherwise produce a comment list with exact section references. Do not rewrite the original text.
```

### 11. Translate a section

**Setup:** Select the executive summary.

```text
Translate the selected executive summary into French. Preserve meaning, figures, business terminology, and paragraph structure. Use a professional tone. Insert the translation under the heading French Version without replacing the original text.
```

### 12. Create a glossary

**Setup:** Use the full proposal.

```text
Identify technical and business terms in this document. Add a Glossary appendix as a table with Term, Plain-Language Definition, and Business Context. Include relevant terms such as AI Governance, Process Automation, Data Modernization, Risk Assessment, and Operational Efficiency. Avoid introducing unsupported technical claims.
```

### 13. Create an implementation checklist

**Setup:** Use the recommendations section.

```text
Turn the implementation recommendations into a readiness checklist grouped under Business, Technical, Data, Security and Compliance, and Change Management. Use checkboxes and short action statements. Insert it at the end of the document. Keep open requirements marked as not yet verified.
```

### 14. Add a professional cover page

**Setup:** Use the existing proposal.

```text
Add a separate professional cover page with title AI-Powered Finance Process Modernization, client Contoso Financial Services, prepared by Consulting Advisory Team, date December 2026, and classification Fictional Demo Material. Use a modern consulting layout with strong typography and subtle visual elements. Preserve all existing content. If direct cover-page insertion is unsupported, create the cover content and tell me how to use Insert > Cover Page.
```

### 15. Apply organizational fonts and colors

**Setup:** Use fictional Contoso branding.

```text
Apply these fictional Contoso brand guidelines throughout this document: primary Navy #17365D, secondary Teal #008C95, accent Light Blue #DCEAF3; headings Aptos Display Bold, body Aptos 11 pt, title 24 pt, section headings 16 pt. Use navy for major headings, teal for subheadings, and light-blue table header shading. Keep consistent spacing and margins. Preserve all text, tables, and figures. If direct theme editing is unsupported, provide precise Word Design and Styles steps.
```

### 16. Add headers, footers, and page numbers

**Setup:** Use the branded proposal.

```text
Add a header with Contoso Financial Services on the left and Finance Process Modernization Proposal on the right. Add a footer with Fictional Demo Material on the left, page number in the center, and December 2026 on the right. Keep the cover page free of header and footer, and start page numbering on the main content. If direct insertion is unavailable, explain the Word Insert and Layout steps.
```

### 17. Add a document information page

**Setup:** Use the proposal with a cover.

```text
After the cover page, add a Document Information page with a table containing Document Title, Version 1.0, Prepared By Consulting Advisory Team, Client Contoso Financial Services, Date December 2026, Status Draft for Review, and Classification Fictional Demo Material. Add a brief Document Purpose section. Apply the existing document theme.
```

### 18. Improve table formatting

**Setup:** Use the roadmap and action tracker tables.

```text
Review all tables and standardize their appearance: consistent table styles, highlighted header rows, readable column widths, cell alignment and padding, and repeating header rows for tables spanning pages where supported. Use the fictional navy and teal brand palette. Preserve every value and label.
```

### 19. Add a visual callout box

**Setup:** Use the executive summary.

```text
Identify the strongest supported recommendation in the executive summary. Add a concise callout titled Key Recommendation with the recommendation, potential business value, and immediate decision needed. Use a light-blue background and navy heading. Do not invent evidence or claim the client has approved the recommendation. If a text box cannot be inserted directly, supply the content and Word steps.
```

### 20. Standardize the entire document

**Setup:** Use the completed proposal.

```text
Review and standardize the entire document: heading hierarchy, font family and size, paragraph spacing, lists, tables, page breaks, section spacing, and alignment. Follow the fictional Contoso theme. Preserve all facts and meaning, and flag formatting that still requires manual adjustment.
```

### 21. Create a visual risk assessment

**Setup:** Use the completed proposal.

```text
Create a professional risk assessment visual
for the finance modernization proposal.

Include these illustrative risks:
- Data Security
- Integration Complexity
- AI Accuracy
- Employee Adoption
- Implementation Cost

Present them using a visually engaging
risk matrix or infographic.

Use colors to distinguish risk categories.

Do not assign risk ratings without supporting evidence.

Insert the visual under Risks and Mitigation Strategies.
```

## Suggested live demonstration sequence

1. Paste the fictional rough notes and run **Rough Notes Prompt 1** to generate the proposal.
2. Demonstrate **3 (text to table)**, **14 (cover page)**, **15 (branding)**, and **4 (table of contents)** for Word-specific document design.
3. Demonstrate **7 (consistency review)**, **10 (review comments)**, and **9 (action tracker)** for quality and collaboration.
4. Finish with **Rough Notes Prompt 2** for client validation questions and **Rough Notes Prompt 3** for a readiness checklist.

**Feature note:** Copilot can draft and edit content, but inserting native Word elements such as an automatic table of contents, page fields, cover page, comments, and some formatting elements may require native Word controls depending on the available Copilot experience.
