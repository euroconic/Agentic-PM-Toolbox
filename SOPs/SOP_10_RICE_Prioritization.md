# SOP 10: RICE Prioritization & Scoring 📈

**Objective**: Use a quantitative framework (Reach, Impact, Confidence, Effort) to rank backlog items objectively and eliminate "vibe-based" decision-making.

### Prerequisites
- A refined backlog of initiatives (`backlog_refined.md`).
- Access to the `senior_pm_strategic.md` and `data_analyst.md` personas.

### Step-by-Step Procedure

1.  **Framework Setup**:
    > *"Agent, we are going to use the RICE framework. For each item in `backlog_refined.md`, calculate: 
    - **Reach**: How many users will this affect in a quarter?
    - **Impact**: Score 1-3 (3=Massive, 0.25=Minimal).
    - **Confidence**: 0-100% (How sure are we about these scores?).
    - **Effort**: Person-months (Estimate with the **Engineering Manager** persona)."*

2.  **The Data-Driven Score**:
    > *"Act as the **Data Analyst**. For the 'Reach' and 'Confidence' scores, look at our recent usage data or synthetic research summaries. Are our estimates realistic? Adjust based on data."*

3.  **Calculation**:
    > *"Apply the formula: `(Reach * Impact * Confidence) / Effort`. Generate a ranked table in Markdown."*

4.  **The "Confidence" Deep-Dive**:
    > *"For any item with less than 50% Confidence, suggest a 1-day 'Spike' or experiment we can run to increase our understanding of the risk."*

5.  **Finalize**:
    > *"Save the final RICE table to `strategy/RICE_Prioritization.md` and flag the top 3 'High-ROI' items for the next sprint."*

---
*Success Metric: The team has a transparent, numbers-based justification for why we are working on Task A instead of Task B.*
