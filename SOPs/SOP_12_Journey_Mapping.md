# SOP 12: User Journey Mapping 🗺️👤

**Objective**: Visualize the end-to-end path a user takes to solve their problem, identifying friction points and "Magic Moments" where AI adds the most value.

### Prerequisites
- An ICP definition (`SOP_09`) and a high-level user flow.
- Access to the `ux_researcher.md` and `senior_pm_strategic.md` personas.

### Step-by-Step Procedure

1.  **The "Current State" Path**:
    > *"Act as the **UX Researcher**. Map out the 7-step journey a user takes today to solve [Problem] WITHOUT our product. Identify the top 3 moments of highest frustration."*

2.  **The AI-Native "Future State"**:
    > *"Now, map the journey using our product. How does the AI agent eliminate or automate those frustration points? Where is the first 'Magic Moment' (Aha! moment) in the new journey?"*

3.  **Friction Audit**:
    > *"Load the **Solution Architect** persona. Where are the technical friction points in this new journey? (e.g., high latency during step 3, or complex onboarding). Suggest a 'Graceful Degradation' play for each."*

4.  **Visualization (Mermaid)**:
    > *"Create a Mermaid `sequenceDiagram` or `flowchart` showing the 'Happy Path' vs. the 'Failure Path' for the core user journey."*

5.  **Continuous Improvement**:
    > *"Identify 3 specific metrics we can track to measure 'Drop-off' at each step of the journey. Save the map to `ux/User_Journey_Map.md`."*

---
*Success Metric: The team understands the emotional and functional journey of the user, leading to more empathetic and effective product decisions.*
