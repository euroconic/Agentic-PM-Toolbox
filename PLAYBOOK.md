# The AI PM Playbook: Actionable Agentic Plays 📝

These plays are repeatable recipes for the most common high-value tasks an Agentic PM performs.

## Play 01: The Zero-to-MVP Sprint (3 Days)

**Objective**: Move from a problem statement to a functional, interactive prototype.

- **Day 1: Discovery & Prompt-Hacking**: 
    - Use common personas to refine the problem.
    - Create a single-file React/HTML prototype to "feel" the UX.
- **Day 2: Tooling & Orchestration**: 
    - Define the core "Tools" (APIs, search, file access) the agent needs.
    - Set up the basic multi-agent flow.
- **Day 3: Verification & Vibe Policing**: 
    - Run the prototype with 5 test users.
    - Polish the aesthetics and transitions (Vibe Coding).

## Play 02: Research & Synthetic Discovery

**Objective**: Validate hypotheses without waiting for 2 weeks of user interviews.

1.  **Select Personas**: Load 3 distinct personas (e.g., Skeptic, Power User, Executive).
2.  **Context Loading**: Feed the agent your current PRD or mockup.
3.  **Run the "Round Table"**: Ask the agent: *"Critique this proposal from three perspectives. Identify where my value proposition is weakest for each."*
4.  **Synthesize**: Use the agent to find recurring pain points across the synthetic feedback.

## Play 03: The Bias & Safety Audit

**Objective**: Ensure your agent doesn't hallucinate or provide harmful suggestions.

- **Step 1: The Adversarial Prompt**: Ask the agent to break its own rules or generate "toxic" content.
- **Step 2: PII Leak Test**: Check if the agent reveals any sensitive data from its training or context.
- **Step 3: Hallucination Drill**: Give the agent a "trap" question with no right answer.
- **Step 4: Report**: Document the failures and update the "System Prompt" to remediate.

## Play 04: The "Weekly Pulse" Automation

**Objective**: Generate a high-quality status report by reading your actual work.

1.  **Command**: `Agent, read task.md and my terminal history for the last 5 days.`
2.  **Filter**: `Filter out the noise and identify the top 3 accomplishments, 2 blockers, and next week's focus.`
3.  **Format**: `Draft this into a Slack message for the team and a bulleted email for the Executive sponsor.`
4.  **Verification**: Review and hit send.

## Play 05: The Vision-Native Algorithm

**Objective**: Use AI to "see" and categorize real-world data (e.g., product health, UI bugs, or document sentiment).

1.  **Ingestion**: `Agent, use your vision tool to look at [Image Path].`
2.  **Logic Definition**: `Define a scoring rubric (1-10) for [Metric, e.g., Plant Health]. Base the score on [Criteria, e.g., Leaf color, drooping, soil dryness].`
3.  **Prototyping**: `Write a Python script that takes this scoring logic and applies it to a folder of 100 images.`
4.  **Verification**: `Run the script and output a CSV with the Health Score and the reasoning for each. Manual review 10% for accuracy.`

---
*Add your own plays as you discover new agentic patterns!*
