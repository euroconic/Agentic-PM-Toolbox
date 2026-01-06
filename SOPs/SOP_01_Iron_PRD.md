# SOP 01: The "Iron PRD" Automation 🦾

**Objective**: Move from a messy discovery call to a developer-ready PRD in under 10 minutes.

### Prerequisites
- Raw transcripts or notes from discovery calls (`call_notes.md`).
- Access to the `head_of_product.md` and `senior_pm_ai.md` personas.

### Step-by-Step Procedure

1.  **Ingestion**: 
    > *"Agent, read `call_notes.md`. Identify the user's core pain point and the 'Job to be Done.' Ignore the feature requests for now—focus on the problem."*
    
2.  **Constraint Definition**:
    > *"Now, act as a **Business Analyst**. What are the technical and business constraints for solving this? Specifically, think about inference latency and PII privacy."*

3.  **The Draft**:
    > *"Draft the PRD. Use the template in `PLAYBOOK.md`. Include a section called 'AI Quality Benchmarks' where you define exactly what 'Success' looks like for the LLM output."*

4.  **The Review Loop**:
    > *"Act as the **Head of Product**. Audit this PRD. Is it focusing on Outcomes or just Outputs? Is it feasible for our current team? Suggest 3 improvements."*

5.  **Finalize**: Review the improvements and tell the agent: *"Update the PRD and save as `PRD_Final.md`. Then, generate 5 Gherkin-style user stories for the MVP."*

---
*Success Metric: A dev should be able to read the final PRD and start an implementation plan without asking more than 2 clarifying questions.*
