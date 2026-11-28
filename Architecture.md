# Architecture

## Project layout

```
.
├── main.go                  # Entry point, calls StartCLI()
├── cli.go                   # Menu loop, model selection, manual PowerShell
├── go.mod                   # Module "GeneralERM"
└── tools/
    ├── getmodels.go         # GetModels(), PrintModels()
    ├── powershell.go        # RunPowerShell()
    └── useaipowershell.go   # StartAIPowerShellSession(), sendChatRequest(), extractCommand()
```

The project uses only the Go standard library.

## Components

### `cli.go`

- `StartCLI()` runs the main loop, reads menu choices from standard input, and keeps the currently selected model name.
- `handleSelectModel()` calls `GetModels()` and lets the user pick one.
- `handlePowerShell()` reads a command and calls `RunPowerShell()`.

### `tools/getmodels.go`

- `GetModels()` sends `GET /v1/models` and returns the list of model IDs.
- `PrintModels()` prints the list. It is currently not used by the CLI.

### `tools/powershell.go`

`RunPowerShell(command)` runs:

```
powershell -NoProfile -NonInteractive -Command "<command>"
```

Behavior:

- Empty command: returns an error.
- Failure: returns any stdout together with an error that includes stderr details.
- Success with empty stdout but non-empty stderr: returns stderr as the output, without an error.

### `tools/useaipowershell.go`

- `StartAIPowerShellSession(modelID)` runs the interactive agent session and the step loop.
- `sendChatRequest()` posts the conversation to `/v1/chat/completions` with temperature `0.2` and returns the first choice's message.
- `extractCommand()` pulls the text between the first `<cmd>` and the first `</cmd>`.

## Data flow

1. `main` starts the CLI.
2. The user selects a model (option 1); its ID is stored in memory.
3. In agent mode the user's goal is added to the conversation history.
4. The history is sent to LM Studio. The reply is stored in the history.
5. If the reply has a `<cmd>` block, it is executed and the result is appended to the history as a user message; go to step 4.
6. Otherwise the reply is shown as the final answer.

See [Agent Loop](Agent-Loop) for details.