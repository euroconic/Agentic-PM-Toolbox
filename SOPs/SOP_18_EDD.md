# SOP 18: Eval-Driven Development (EDD) 🛡️📊

**Objective**: Ensure that your AI features are reliable and high-quality by benchmarking outputs against a "Golden Dataset" of expected results.

### Step-by-Step Procedure

1.  **Create the Golden Dataset**:
    Create a folder `/evals/dataset/`. Inside, create a file `golden_cases.json` with 10-20 "Input vs. Expected Output" pairs.
    > *"Act as the **QA Specialist**. Generate 10 difficult edge-case inputs for our [Feature] and write down exactly what the 'Perfect' AI response would look like."*

2.  **Define the Success Metrics**:
    Choose 2-3 metrics to track:
    - **Accuracy/Faithfulness**: Does the output match the fact in the input?
    - **Latency**: Is the response time < 2 seconds?
    - **Vibe/Tone**: Does it sound like our professional persona?

3.  **Run the Benchmark**:
    > *"Agent, run an automated loop. Pass every input from `golden_cases.json` through our feature and save the result to `evals/logs/latest_run.md`. Compare the result to the Expected Output."*

4.  **Identify "Accuracy Drift"**:
    > *"Act as the **Data Analyst**. Analyze the latest run. Which inputs failed? Is there a pattern? (e.g., it always fails on Polish grammar)."*

5.  **Iterative Prompt Optimization**:
    Update your `PROMPT_LIBRARY.md` or `PERSONAS/` based on the failures. 
    > *"Update the MLX Engineer persona to specifically handle Polish language tokens better, then re-run the benchmark."*

6.  **The "Quality Gate"**:
    Do not proceed to a release until you hit a **90% Success Rate** on your Golden Dataset.

---
*Success Metric: You move from 'it looks okay' to 'I have data proving this works at 95% accuracy'.*
