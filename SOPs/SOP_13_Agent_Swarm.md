# SOP 13: The Agent Swarm Workflow 🤖🐝

**Objective**: Orchestrate a team of specialized AI agents to build complex, multi-domain products with high velocity and zero architectural drift.

### Prerequisites
- A project with distinct domains (e.g., UI, ML, Systems, QA).
- Access to the high-fidelity persona vault in `/PERSONAS`.

### Step-by-Step Procedure

1.  **Define the Swarm Roles**:
    Identify the core domains required for the project. For example:
    - **Architect (UI/UX)**: Focuses on the frontend and design system.
    - **Specialized Engineer (ML/Backend)**: Focuses on the core logic or engine.
    - **Systems Integrator**: Bridges the bridge between UI and Backend/OS.
    - **QA / Eval Agent**: Focuses on verification and metrics.

2.  **Assign Strengths (Model Tiering)**:
    Use **SOP 14** to assign the most capable LLM to the most complex reasoning tasks (e.g., Systems Integration).

3.  **The Parallel Build (Skeletal Phase)**:
    > *"Agent, spin up the Swarm. Agent 1 (UI) builds the skeletal interface with mock data. Agent 2 (Engine) builds the core logic CLI. Neither agent should wait for the other; use standardized interface specs to decouple them."*

4.  **The Integration Bridge**:
    > *"Act as the **Systems Integrator**. Hook the interface events to the engine logic. Use the communication protocol defined in `CLAUDE.md` to ensure zero architectural drift."*

5.  **Role-Based Handoffs**:
    Document handoffs in a sequence diagram using the **Technical Writer** persona. This ensures that when the "Engine" changes, the "Integrator" knows exactly where to update the hooks.

6.  **The Quality Gate**:
    > *"Act as the **QA Agent**. Run the automated benchmarks for latency and accuracy. Until we hit the targets defined in the PRD, the iteration is NOT complete."*

---
*Success Metric: A complex product is built in parallel by specialized experts, reducing 'context noise' and increasing build quality.*
