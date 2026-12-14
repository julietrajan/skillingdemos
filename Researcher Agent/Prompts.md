# Researcher Agent Demo | KPMG-Relevant Banking Risk Advisory

> **Demo disclaimer:** Contoso Financial Services is fictional. Do not upload confidential KPMG or client data. This is a training scenario, not regulatory or legal advice.

## Scenario
A fictional Indian bank, **Contoso Financial Services**, has asked an advisory team to identify emerging banking risks and prepare questions for its Audit and Risk Committee.

## Learning objectives
- Demonstrate multi-step, source-cited research using **Researcher in Microsoft 365 Copilot**.
- Distinguish regulatory requirements from guidance and recommendations.
- Turn external research into client-ready discovery questions.

## Assets and setup
- Microsoft 365 Copilot access with **Researcher** available.
- Public web sources; no client data is needed for the first prompt.
- Optional: create a fictional `Client_Brief.md` containing the following:

### Optional client brief (copy into a separate file if desired)
**Client:** Contoso Financial Services (fictional)  
**Location:** India  
**Business:** Retail and SME banking  
**Situation:** Expanding digital banking, third-party cloud services, and internal AI pilots.  
**Leadership request:** A prioritized view of operational resilience, cybersecurity, fraud, third-party and AI governance risks.  
**Constraints:** Recommendations should be practical and clearly distinguish confirmed obligations from emerging practices.

## Demo 1: External regulatory and risk landscape
Open **Researcher** in Microsoft 365 Copilot. Optionally attach the fictional client brief. Paste:

```text
Act as a senior risk advisory consultant supporting Contoso Financial Services, a fictional Indian retail and SME bank.

Research the current Indian banking risk landscape, focusing on:
1. RBI expectations and recent regulatory developments relevant to operational resilience.
2. Cybersecurity and third-party technology risks.
3. Digital fraud and customer protection.
4. Governance of AI systems used in banking.

Produce an executive advisory report with:
- A concise summary of the five most material risk themes.
- A table showing each risk, potential business impact, relevant official guidance or regulation, and a practical management response.
- An explicit distinction between binding requirements, regulatory guidance, and suggested good practices.
- A prioritized list of questions for management.

Prioritize official RBI and other authoritative primary sources. Cite each significant factual claim with a source and publication date. Do not invent legal requirements. State when evidence is incomplete or jurisdiction-dependent.
```

### Follow-up: Audit and Risk Committee briefing

```text
Using the sources from your research, draft ten questions the Audit and Risk Committee should ask management. For each question, explain the risk, the evidence the committee should request, and what an adequate management response might cover. Separate sourced facts from recommendations.
```

## Demo 2: AI governance advisory

```text
A fictional Indian financial services organization plans to deploy Microsoft 365 Copilot and AI agents across Finance, HR, Legal, and Customer Operations.

Research an AI governance assessment approach using ISO/IEC 42001, the NIST AI Risk Management Framework, relevant Indian privacy and banking requirements, and the EU AI Act only where its territorial scope may be relevant.

Deliver:
1. A table of governance risks, recommended controls, accountable functions, and assessment evidence.
2. Fifteen client discovery questions.
3. A pragmatic 30/60/90-day assessment roadmap.
4. Citations to primary sources, with clear notes on which frameworks are voluntary and which rules may be legally binding.

Do not assume every framework or law applies to the client. Identify applicability questions explicitly.
```

## Presenter talk track
1. **Set the scene:** “An advisory team needs to understand the external risk landscape before assessing the client.”
2. **Run Researcher:** Point out the breadth of sources and the structured report.
3. **Inspect citations:** Open a cited official source and check that the claim is supported.
4. **Ask a follow-up:** Show how research becomes concrete committee questions.
5. **Transition:** “Now that we know what to look for, Analyst can examine the client’s internal data.”

## What to validate live
- Does the output cite primary sources and dates?
- Does it distinguish mandatory obligations from recommendations?
- Are assumptions, jurisdiction, and uncertainties explicit?
- Can a consultant trace each major recommendation to evidence?

## Suggested timing
- Introduction: 2 minutes
- Research prompt: 5–8 minutes (execution time varies)
- Citation review and follow-up: 4 minutes
- Wrap-up: 1 minute

## References
- [Microsoft Learn: Researcher agent](https://learn.microsoft.com/en-us/copilot/manage/researcher-agent)
- [Reserve Bank of India](https://www.rbi.org.in/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [ISO/IEC 42001 overview](https://www.iso.org/standard/81230.html)
