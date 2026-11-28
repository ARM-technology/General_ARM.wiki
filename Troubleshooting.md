# Troubleshooting

## Cannot connect to LM Studio

Symptoms: an error when selecting a model or when the agent starts (the model-listing error message is in Arabic and means "could not connect to LM Studio").

Checks:

1. Is LM Studio running with the local server **started**?
2. Is the server port **1235**? The default is `1234`. See [Configuration](Configuration).
3. Open `http://localhost:1235/v1/models` in a browser. You should see JSON.
4. Check that a firewall or security tool is not blocking local connections.

## "No models loaded in LM Studio"

Load a model in LM Studio, then choose option `1` again.

## "No model selected. Please select a model from option [1] first."

Agent mode needs a model. Go back to the main menu and choose option `1` before option `3`.

## `unexpected status code: ...`

LM Studio answered with an error. Common causes: the model was unloaded, the model ID changed, or the request is too large. Re-select the model with option `1`.

## `empty response from model`

The server returned no choices. Reload the model in LM Studio and try again.

## The model answers in text instead of running commands

The model is not following the `<cmd>...</cmd>` format. Try:

- A larger or better instruction-following model.
- Rephrasing the goal as an action ("List the files in C:\Users\Me\Downloads").

## The agent stops without a final answer

The 10-step limit was reached. Ask a follow-up like "Summarize what you found so far", or break the task into smaller goals. See [Agent Loop](Agent-Loop).

## The session becomes slow or errors after many steps

Command output and history accumulate and may exceed the model's context window. Leave the agent session with `back` to clear the history, and avoid goals that print very large outputs (for example, listing an entire drive). Ask for filtered or limited output instead (`Select-Object -First 20`).

## The program hangs

No timeout is set for the model request or for PowerShell commands. A long-running command or a stalled model will block the session. Press `Ctrl+C` to stop the program.

## `powershell` is not recognized

Make sure Windows PowerShell is installed and on your `PATH`. General ARM calls the `powershell` executable.

## Build errors about the Go version

`go.mod` declares `go 1.26.5`. Update Go, or lower the version in `go.mod` if you know your Go version works with the code.