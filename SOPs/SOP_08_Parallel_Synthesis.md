# SOP 08: Parallel Research Synthesis 🌪️

**Objective**: Rapidly synthesize insights from 10+ user interviews or document sets simultaneously using parallel agent orchestration.

### Prerequisites
- A folder containing multiple interview transcripts (`research/interview_01.md`, etc.).
- Access to the `ux_researcher.md` and `senior_pm_strategic.md` personas.

### Step-by-Step Procedure

1.  **Batch Ingestion**:
    > *"Agent, identify all markdown files in the `/research` directory. For each file, create a concise summary focusing ONLY on 'Pain Points' and 'Feature Requests'."*

2.  **Parallel Execution (Cross-Platform Pattern)**:
    - *In Antigravity*: Tell the agent to "Process each file and save the summary as `research/summary_[name].md`."
    - *In Claude Code*: Use the sub-agent capability: `Agent, spin up 5 sub-agents to analyze the interview files in parallel. Each agent should output a standardized JSON schema of findings.`

3.  **The Master Synthesis**:
    > *"Now, read all the individual summaries. identify the 'Top 5 Recurring Themes' across all interviews. Rank them by frequency and emotional intensity (how much did the user complain?)"*

4.  **The Strategic Pivot**:
    > *"Act as the **Strategic Senior PM**. Based on these 5 themes, which part of our current roadmap in `SOP_06_Outcome_Roadmap.md` is now invalidated? Suggest a pivot."*

5.  **Golden Quote Extraction**:
    > *"Find 3 verbatim quotes that perfectly illustrate the most common pain point. Format these for a presentation to stakeholders."*

---
*Success Metric: You should be able to process 10 hours of interviews into a high-fidelity strategic brief in under 15 minutes.*
