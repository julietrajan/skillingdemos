# Researcher Agent Demo: Audit Planning and Risk Research

> **Scenario:** An independent audit team is planning a review of a fictional financial services organization, Contoso Financial Services. All examples are for training. No actual client data is required.

## Learning objectives
- Use Microsoft 365 Copilot **Researcher** for multi-step, source-cited research.
- Connect emerging risks, applicable standards, and regulatory guidance to an audit plan.
- Turn research into audit questions, evidence requests, and a risk-based work program.

## Preparation and assets
1. Open **Researcher** under Agents in Microsoft 365 Copilot.
2. Use public sources for the first demo. No upload is required.
3. Optionally provide this fictional engagement context in the prompt:
   - **Organization:** Contoso Financial Services, a fictional financial services provider.
   - **Operations:** Digital customer services, third-party cloud systems, accounts payable, and internal AI pilots.
   - **Engagement:** Risk-based internal audit planning, not a statutory audit opinion.
   - **Jurisdiction:** Not specified. Identify jurisdiction-dependent requirements rather than assuming they apply.

## Demo 1: Research emerging audit risks

### Prompt

```text
Act as an internal audit research specialist preparing a risk-based audit plan for Contoso Financial Services, a fictional financial services organization.

Research current and emerging risks in:
1. Cybersecurity and access management.
2. Third-party and cloud service providers.
3. Financial reporting and accounts payable controls.
4. Operational resilience and business continuity.
5. Governance and responsible use of AI.

For each area, provide:
- Risk description and potential business impact.
- Relevant authoritative standards or guidance (such as the IIA Global Internal Audit Standards, NIST CSF 2.0, and NIST AI RMF, where appropriate).
- Example controls an auditor might expect.
- Suggested audit procedures and evidence to request.
- A qualitative risk priority with an explicit rationale.

Produce a concise, source-cited audit planning brief with a risk matrix. Cite primary sources and dates. Distinguish requirements from voluntary guidance. Do not assume a jurisdiction or invent company-specific findings.
```

### Follow-up: Audit committee briefing

```text
Using the research above, draft ten questions an Audit Committee could ask management. For each, include the underlying risk, the evidence management should provide, and a suggested follow-up audit procedure. Separate sourced facts from professional recommendations.
```

## Demo 2: AI governance audit readiness

### Prompt

```text
A fictional organization is introducing Microsoft 365 Copilot and custom AI agents into Finance, HR, Procurement, and Customer Operations.

Research a practical internal audit approach to AI governance using the NIST AI Risk Management Framework and ISO/IEC 42001 as reference frameworks.

Deliver:
1. A risk-and-control matrix covering data protection, access, human oversight, model reliability, third-party dependencies, and monitoring.
2. Fifteen interview questions for process owners.
3. An evidence request list, with examples of policies, access logs, assessments, and monitoring reports.
4. A suggested 30/60/90-day audit readiness roadmap.
5. Open questions about legal and regulatory applicability.

Cite authoritative sources. Explain that voluntary frameworks are not automatically legal requirements. Do not state that the organization is compliant or noncompliant without evidence.
```

### Follow-up: Convert research into an audit work program

```text
Turn the AI governance assessment into an audit work program with columns: Risk, Control Objective, Audit Procedure, Evidence Required, and Potential Exception. Prioritize the tests and explain your assumptions.
```

## Presenter flow (12–15 minutes)
1. **Set the context (2 min):** An audit team needs a defensible starting point before fieldwork.
2. **Run Demo 1 (5 min):** Highlight cross-source synthesis and citations.
3. **Inspect a citation (2 min):** Check that the source actually supports the statement.
4. **Run a follow-up (3 min):** Convert research into audit committee questions.
5. **Close (1–3 min):** Researcher informs audit planning; it does not establish audit findings.

## What to emphasize
- Researcher helps with external evidence and planning, not transaction-level testing.
- Audit scope, applicability, and risk ratings require professional judgment.
- Verify citations, publication dates, and whether a standard is mandatory.

## Useful references
- [Researcher in Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/manage/researcher-agent)
- [IIA Global Internal Audit Standards](https://www.theiia.org/en/standards/2024-standards/global-internal-audit-standards/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
