# Antigravity CLI & Control Commands ⌨️

Mastering the agentic workflow in Google Antigravity requires a mix of keyboard shortcuts and structured control patterns. 

## ⌨️ Essential Keyboard Shortcuts

*Note: These may vary based on your local configuration.*

| Action | Shortcut |
| :--- | :--- |
| **Summon Agent** | `Cmd + I` (or custom trigger) |
| **Accept All Changes** | `Cmd + Shift + A` |
| **Reject All Changes** | `Cmd + Shift + R` |
| **Open Chat History** | `Cmd + Option + H` |
| **New Task Boundary** | `Cmd + Option + T` |
| **Toggle Terminal** | `Ctrl + \`` |

## 🏗️ Structured Control Patterns

To keep your agent efficient and focused, use these structural triggers in your chat.

### 1. The "Plan-First" Trigger
Always ask for a plan before execution to save tokens and prevent "code rot."
> *"Research [Component] and create an implementation plan. DO NOT write code yet."*

### 2. The "Verify" Loop
After an execution phase, trigger a verification task.
> *"Now act as a QA Specialist and verify the changes in [File]. Run terminal tests and create a walkthrough.md."*

### 3. Context Pruning
If the agent is getting confused, reset the context.
> *"Forget previous conversation context about [Topic]. Let's focus purely on [New Topic] using only [Specific Files]."*

## 🐚 Suggested Shell Aliases

Add these to your `.zshrc` or `.bashrc` to rapidly trigger agentic workflows from the terminal.

```bash
# Summarize current progress based on task.md
alias agent-status="echo 'Agent, summarize my progress and next steps based on task.md' | pbcopy"

# Kick off a PRD generation
alias agent-prd="echo 'Agent, read meeting_notes.md and draft a comprehensive PRD in prd/.' | pbcopy"

# Run a quick bug diagnostic
alias agent-debug="echo 'Agent, I am seeing an error in the logs. Analyze the stack trace and suggest a fix.' | pbcopy"
```

## 🧠 Pro-Tip: The "Chain of Thought" Request
If a task is complex, explicitly ask the agent to think before it acts.
> *"Think step-by-step. First, analyze the imports. Second, check the types. Third, suggest the modification."*

---
*Power users spend 30% of their time planning and 70% of their time verifying. The agent does the middle 100%.*
