# SOP 17: Trust Gap Detection (Latency/Feedback) 🟠⌛

**Objective**: Detect and mitigate "Trust Gaps" in the customer journey caused by technical latency or non-deterministic AI outputs.

### What is a "Trust Gap"?
A Trust Gap happens when the user takes an action (e.g., clicks Record) but doesn't see an immediate feedback loop. The "Black Box" of processing time (2-5s) is where users often self-censors or assume the system has failed.

### Step-by-Step Procedure

1.  **Identify the "Black Boxes"**:
    Use **SOP 12 (Journey Map)** to find any step that takes >500ms (e.g., model cold-start, API response time, local transcription).

2.  **The Foveal Feedback Audit**:
    > *"Act as the **UX Researcher**. During the processing time of Step [X], where is the user looking? Is there a visual signal in that exact location showing the 'Brain' is working?"*

3.  **Implement Progressive Indicators**:
    Instead of a static spinner, use progressive feedback:
    - **Step 1 (0-100ms)**: Instant haptic or audio "tock" to confirm capture.
    - **Step 2 (100ms-2s)**: Streaming progress (e.g., 1-99% progress bar or a shifting 'pulse' that responds to voice).
    - **Step 3 (The Result)**: Animated reveal of the text to bridge the gap between "Processing" and "Insertion."

4.  **Vibe Policing the Wait**:
    > *"Act as the **Designer**. Propose a micro-animation for the 'Pill' that makes the 3s wait feel like 1s. (e.g., a glassmorphic shimmer vs. a blinking cursor)."*

5.  **Smart Status Codes**:
    Don't show "Error 500." Feed the error back to the agent to generate human-readable recovery advice: *"I heard you, but the background engine is still starting up. Hold one more second..."*

---
*Success Metric: Your P99 latency remains the same, but the user's PERCEIVED latency is reduced by 50% through high-fidelity feedback.*
