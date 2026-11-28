# General ARM Wiki

**General ARM** is a lightweight Go command-line agent that lets a local LLM (served by [LM Studio](https://lmstudio.ai/)) operate a Windows machine through PowerShell.

You describe a goal in plain language. The model decides which PowerShell commands to run, reads their output, and continues until the task is done.

> **Status:** v1 beta

## Start here

| Page | What you will find |
|---|---|
| [Getting Started](Getting-Started) | Requirements, installation, first run |
| [Usage](Usage) | The menu, manual mode, and agent mode |
| [Configuration](Configuration) | Changing the LM Studio endpoint, step limit, temperature, and prompt |
| [Architecture](Architecture) | Project layout and how the pieces fit together |
| [Agent Loop](Agent-Loop) | The `<cmd>` protocol and the step-by-step execution cycle |
| [Security](Security) | Risks and how to reduce them |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Development](Development) | Building, extending, and contributing |

## Quick summary

```
You ──► goal ──► LLM (LM Studio) ──► <cmd>Get-Process</cmd>
                     ▲                      │
                     │                      ▼
             command output  ◄────── PowerShell executes
```

⚠️ In agent mode, commands from the model run **immediately and without confirmation**. Read [Security](Security) before using it.