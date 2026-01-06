# SOP 05: AI-Assisted Backlog Review 🧹

**Objective**: Clean, refine, and prioritize the product backlog to ensure items meet the "Definition of Ready" (DoR).

### Prerequisites
- A list of backlog items (CSV, Markdown, or Jira export).
- Access to the `senior_pm_strategic.md` and `engineering_manager.md` personas.

### Step-by-Step Procedure

1.  **Ingestion & Scrutiny**:
    > *"Agent, read `backlog_raw.md`. For each item, identify if it has a clear Outcome, Acceptance Criteria, and a linked User Problem. Flag anything that is just a 'feature request' without context."*

2.  **The "DoR" Audit**:
    > *"Act as the **Engineering Manager**. For the top 5 flagged items, ask 3 clarifying questions that a developer would need to start working on these. Focus on technical dependencies and scope."*

3.  **Refinement**:
    > *"Rewrite the top 5 items into structured User Stories using the Gherkin format. Ensure each has a 'Technical Feasibility' note based on the **AI Product Engineer** persona."*

4.  **Value-Risk Scoring**:
    > *"Act as the **Strategic Senior PM**. Score these 5 items on a scale of 1-10 for 'Value' (market impact) and 'Risk' (technical or usability). Suggest a priority order."*

5.  **Finalize**:
    > *"Summarize the changes and export the refined backlog into `backlog_refined.md`."*

---
*Success Metric: The refined backlog items should be clear enough for a Sprint Planning session without further major refinement.*
