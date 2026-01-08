# SOP 16: The Product Trio Audit (Agent Edition) 🧠🦾

**Objective**: Conduct a deep-dive cross-functional audit of a product's strategy, UX, and technical feasibility using specialized AI personas to uncover blind spots and technical risks.

### Prerequisites
- A finalized PRD or high-fidelity implementation plan.
- Access to the persona vault: `head_of_product.md`, `ux_researcher.md`, `engineering_manager.md`, and `solution_architect.md`.

### Step-by-Step Procedure

1.  **Preparation**:
    Load the project context (PRD, designs, or current implementation plan) into the session.

2.  **The Multi-Perspective Audit (Parallel Persona Ingestion)**:
    > *"Agent, act as the **Product Trio** (HoP, EM, and UX Researcher). Review this PRD from your respective lenses. Identify one critical 'Risk' and one 'Growth Opportunity' each."*

3.  **Specific Persona Prompts**:
    - **Head of Product (HoP)**: *"Does this outcome align with our long-term vision? Are we solving a hard problem or just adding noise (The 'Data Junkyard' risk)?"*
    - **UX Researcher**: *"Where is the 'Trust Gap' in this journey? Is our feedback loop (UI) fast enough to keep the user engaged?"*
    - **Engineering Manager (EM)**: *"Is this feasible on standard hardware? What is the 'First-Run' complexity for the user?"*
    - **Solution Architect (SA)**: *"Propose an optimization to reduce latency. Should we use an in-process daemon or a background server?"*

4.  **Consolidated Report**:
    > *"Synthesize these critiques into a 'Product Trio Audit Report'. Rank the identified risks by 'Severity' and 'Ease of Mitigation'."*

5.  **The "Pivot or Proceed" Decision**:
    Based on the report, decide if you need to update the PRD or if the project is ready for the **Skeletal Build Phase (SOP 13)**.

---
*Success Metric: You have challenged your own assumptions using the world's most elite mental models before writing a single line of production code.*
