# Agent Loop

This page describes how the AI PowerShell agent works internally.

## The `<cmd>` protocol

The model is given this system prompt:

```
You are General ARM, an autonomous Windows PowerShell assistant.
When you need to run a PowerShell command to inspect the system or perform a task, respond ONLY with:
<cmd>YOUR_POWERSHELL_COMMAND</cmd>

Rules:
1. Output ONLY one <cmd>...</cmd> block when executing a command, with no extra text or markdown.
2. After receiving the command output, decide if another command is needed or if the task is complete.
3. When the task is complete or you are answering the user directly without running a command, respond in plain text without <cmd> tags.
```

| Model reply | What General ARM does |
|---|---|
| Contains `<cmd>...</cmd>` | Runs the command in PowerShell and sends the result back to the model |
| No `<cmd>` block | Prints it as the final answer (`AI > ...`) and waits for your next input |

## Cycle for one instruction

```
user instruction
      │
      ▼
 ┌─► send history to model
 │        │
 │        ▼
 │   reply has <cmd>? ── no ──► print answer, done
 │        │ yes
 │        ▼
 │   run PowerShell
 │        │
 │        ▼
 └── append result as a "user" message
     (at most 10 times)
```

Details:

- The history holds the system prompt, your messages, the model's replies, and the command results.
- A successful command is reported to the model as `Command output:` followed by the output. Empty output becomes `(Command executed successfully with no output)`.
- A failed command is reported as `Command failed with error:` with the error and any output, so the model can try a different approach.
- If the request to LM Studio fails, the error is printed and the current instruction stops.

## Limits and behavior to know about

- **10 steps maximum** per instruction. If the model is still issuing commands after step 10, the loop ends **without printing a final message**. Ask a follow-up such as "summarize what you found" to get an answer.
- **Only the first `<cmd>` block** in a reply is executed. Anything else in that reply is ignored.
- **No output truncation.** Large command output goes into the history as is and can exceed the model's context window.
- **History is unbounded** within a session and is lost when you leave it.
- **No timeout** is set on HTTP requests or PowerShell commands, so a hung command or a stalled model will block the session.