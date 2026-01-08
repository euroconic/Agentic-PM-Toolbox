# SOP 19: Agentic Refactoring & Debt Management 🧹🏗️

**Objective**: Prevent "Agentic Drift" and technical debt by using specialized agents to audit, clean, and restructure code segments as the project scales.

### Step-by-Step Procedure

1.  **The Drift Detection Audit**:
    Every 5-10 iterations, run this audit.
    > *"Act as the **Solution Architect**. Review the last 5 files created. Are we repeating logic? Are there 'zombie' functions that are no longer used? List the top 3 architectural debts."*

2.  **Atomic Task Isolation**:
    Do not ask the agent to "Refactor the whole app." Instead, pick one component.
    > *"Refactor the IPC (Inter-Process Communication) layer in `voicetyper_menu.py`. Modularize the status updates so we can easily add new progress states."*

3.  **The "Safety First" Protocol**:
    Before any refactor:
    - Ensure you have a recent commit or backup.
    - Run **SOP 18 (Evals)** to have a baseline of "Working" behavior.

4.  **Handoff Verification**:
    After the refactor:
    > *"Act as the **QA Agent**. Check all imports and cross-file dependencies. Does the new structure break the UI bridge? Run the skeletal build command to verify."*

5.  **Documentation Sync**:
    > *"Act as the **Technical Writer**. Update the `CLAUDE.md` File Map to reflect the new structure. Ensure the 'Project Rules' still apply to the modularized code."*

---
*Success Metric: Your codebase remains maintainable and 'understandable' to both the Agent and the Human PM as it grows from MVP to Production.*
