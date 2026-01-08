# AI PM Framework: The Agentic Operating Model 🧠

This framework defines the shift from traditional software development to **Agentic Development**. It provides the mental models for managing AI as a core component of the product.

## 1. Dual-Track Discovery (AI Edition)

In the AI era, discovery isn't just about user needs; it's about **Model Feasibility**.

- **Track A: Opportunity Discovery (User Lens)**:
    - What is the hard user problem?
    - How do we measure the outcome (Value risk)?
    - *Tools*: Opportunity Solution Trees, Synthetic User Persona interviews.
- **Track B: Performance Discovery (Model Lens)**:
    - Can the LLM actually solve this (Feasibility risk)?
    - What is the edge case surface area?
    - *Tools*: Vibe Coding, Prompt Prototyping, manual eval of 50+ samples.

> [!NOTE]  
> The "Intersection" happens when you define the **Eval Metric** that bridges User Value and Model Performance.

## 2. Eval-Driven Development (EDD)

Stop guessing if "the prompt got better." Use metrics.

| Metric Type | Example | Goal |
| :--- | :--- | :--- |
| **Faithfulness** | Does the answer stick to the provided context? | Accuracy & Hallucination control. |
| **Answer Relevancy** | Does it actually answer the user's question? | Utility & Precision. |
| **Sentiment/Vibe** | Does the tone match the brand/persona? | User Experience & Trust. |
| **Safety/Bias** | Does it behave ethically in sensitive scenarios? | Risk Mitigation & Compliance. |

**The Workflow**: Define Evals → Build Golden Dataset → Implement Prompt/Model Change → Run Automated Benchmark.

## 3. Designing for Non-Determinism

AI is non-deterministic. Your UI and product logic must be resilient.

- **Generative UI**: Allow the agent to render components (buttons, sliders, charts) based on the context, rather than fixed menus.
- **Graceful Degradation**: If the model fails or has low confidence, provide a structured fallback (e.g., "Search instead" or "Talk to a human").
- **Human-in-the-Loop (HITL)**: Design clear inspection points for high-stakes decisions (e.g., "Review and Approve" before execution).
- **Context-Aware Feedback**: Instead of generic error messages, feed the error back to the agent so it can self-correct.

## 4. The Product Trio 2.0

- **The PM**: Defines the Outcome and the Eval Metric.
- **The Designer**: Bridges the non-deterministic output with a premium user experience.
- **The Engineer**: Orchestrates the multi-agent bus and external tool integrations.

## 9. Security & Release Lock 🔒

To maintain total human control over the public repository:
- **Command Lock**: No agent is permitted to push to `origin main` or create a new public release without first receiving the secret passphrase: `Release_Github_OK`.
- **Pre-Release Audit**: Before the lock is released, the PM must conduct a manual audit of the `walkthrough.md` and the diff of the proposed release.

## 5. The Agentic Loop: Plan -> Review -> Execute

Working with a "Global Junior Engineer" requires a structured cadence to minimize waste and maximize quality.

1.  **Plan**: The Agent researches the codebase and proposes a detailed `implementation_plan.md`. This is where **Feasibility** is tested.
2.  **Review**: You (the PM or Lead) audit the plan. This is where **Value** and **Usability** are guarded. Do not let the agent start coding until the plan is green.
3.  **Execute**: The Agent implements the changes, updating `task.md` and providing a final `walkthrough.md`.
4.  **Verify**: The cycle closes with the PM running the automated Evals defined in Track B.

## 6. Context Engineering & Project Memory

Passive prompting is dead. Elite Agentic PMs use **Context Engineering** to steer agents.

- **Persistent Memory**: Use a `CLAUDE.md` (or similar) file to store the "Rules of the Game"—style guides, architectural decisions, and active focus areas. This ensures the agent doesn't "forget" the vision across sessions.
- **Role Isolation**: instead of one "Mega-Prompt," use specialized **Personas**. Load only what the agent needs for the current task to save tokens and maintain focus.
- **The "Ground Truth"**: Always maintain a folder of "Ground Truth" documents (transcripts, refined PRDs, example code) that the agent can reference as a quality benchmark.

## 7. Model Tiering: Builders vs. Features

Elite PMs layer models to optimize for both development speed and app performance.

- **Builder Models (Tier 1)**: High-reasoning cloud LLMs (Claude, Gemini 2.0) that act as your Development Swarm.
- **Feature Models (Tier 2)**: Specialized, quantized local models (Whisper, Llama 3B) that run inside your app to provide sub-second latency and total privacy.

## 8. Agentic LUX (Low-friction User Experience)

Designing for AI is about **Invisibility**.

- **Vanishing UI**: Move the feedback loops directly into the user's focus area (The "Floating Pill").
- **Physical Trust**: Use tactile controls (Hold-to-Talk) to solve the privacy "Anxiety" of AI systems.
- **Micro-Feedback**: Turn technical "Black Boxes" (latency) into trust-building moments using reactive animations and haptic confirmation.

---
*The Framework is a living document. Architected with Google Antigravity & Gemini 2.0.*
