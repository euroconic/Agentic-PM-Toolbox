# The Golden Prompt Library: Agentic PM Edition 🏆

Categorized prompts tailored for high-impact Product Management tasks. Use these to kickstart your agentic workflows in Google Antigravity.

## 1. Strategy & Discovery

### The "Strategic Devil's Advocate"
> *"Act as a combination of the **Head of Product** and **Strategic Senior PM**. Review my current product strategy in `strategy.md`. Identify the top 3 Viability risks and 2 Value risks I am ignoring. For each, suggest a small, fast experiment to validate the assumption."*

### Synthetic User Round-Table
> *"Load the personas `ux_researcher.md` and `business_analyst.md`. I am proposing a new feature: [Feature Description]. run a debate between these two personas. The researcher should focus on user friction and trust; the analyst should focus on ROI and inference costs. Summarize their consensus and key disagreements."*

## 2. Definition & Requirements

### The "Iron PRD" Generator
> *"Read my meeting notes in `discovery_notes.md`. Draft a comprehensive PRD in `docs/PRD_v1.md`. Include: Goals, Non-Goals, Success Metrics (Evals), User Stories, and a Technical Feasibility check with the **AI Product Engineer** persona."*

### Edge-Case Brainstorming
> *"I am building a [Feature]. List 10 non-obvious edge cases, focusing on how a non-deterministic AI model might fail (e.g., token limits, weird formatting, context drift). Suggest a 'Graceful Degradation' strategy for each."*

## 3. Prototyping & Design

### The "Generative UI" Architect
> *"Act as a **Fullstack Engineer**. I want to build a widget for [Task]. Design the state machine for this interaction. Then, write a single-file React component using Tailwind CSS that handles streaming responses and has a 'Feedback' loop for the user to correct the AI."*

### Vibe Policing
> *"Review the UI in `frontend/dashboard.tsx`. Identify 3 areas where the 'Vibe' feels basic or generic. Suggest specific micro-animations (Framer Motion) or CSS glassmorphism styles to make it feel 'AI-Native' and premium."*

## 4. Execution & Development

### Pull Request Summarizer for PMs
> *"Read the diff in this Pull Request. Explain in plain English (non-technical) what behavior changes this introduces for the user. Highlight if there are any changes to the AI model configuration or context window."*

### Synthetic Test Data Generator
> *"Create a CSV with 100 rows of diverse user transaction data. Include 'messy' data (incomplete names, weird currencies, outliers) so I can stress-test my Data Analyst agent's cleanup logic."*

## 5. Testing & QA

### The "Hallucination Drill"
> *"Act as a **QA Specialist**. Test my current 'FAQ' agent. Ask 5 increasingly complex and 'trap' questions where the answer is NOT in the source docs. See if the agent admits it doesn't know or if it starts to hallucinate. Report the score."*

### Bias Audit
> *"Review the system prompt in `personas/customer_support.md`. Identify any potential gender, cultural, or technical-level biases in how the agent is instructed to respond. Rewrite the prompt to be more neutral and inclusive."*

## 6. Launch & Marketing

### The "No-Fluff" Release Notes
> *"Read `task.md` and our recent chat history. Draft 'Release Notes' for our users. Do not use corporate speak like 'synergy' or 'empower.' Focus purely on the 'Superpower' each new feature gives the user. Add a 'What's Next' section."*

### Technical Content Transformation
> *"Act as a **Growth Marketing Manager**. Read the technical architecture in `FRAMEWORK.md`. Transform this into a 5-part LinkedIn thread that positions us as 'The Leaders in Agentic Engineering.' Lead with a hook about why 'Prompting is Dead.'"*

---
*Pro Tip: Always provide the agent with the relevant .md files from the `/PERSONAS` folder to get the best results.*
