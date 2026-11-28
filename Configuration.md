# Configuration

General ARM has no configuration file. Settings are constants in the source code, so changing them requires editing the code and rebuilding.

| Setting | Value | File |
|---|---|---|
| Models endpoint | `http://localhost:1235/v1/models` | `tools/getmodels.go` (`modelsEndpoint`) |
| Chat endpoint | `http://localhost:1235/v1/chat/completions` | `tools/useaipowershell.go` (`chatEndpoint`) |
| Temperature | `0.2` | `tools/useaipowershell.go` (`sendChatRequest`) |
| Max steps per instruction | `10` | `tools/useaipowershell.go` (`for step := 1; step <= 10; ...`) |
| System prompt | See [Agent Loop](Agent-Loop) | `tools/useaipowershell.go` (`systemPrompt`) |
| PowerShell flags | `-NoProfile -NonInteractive -Command` | `tools/powershell.go` |

## Use LM Studio's default port

Change both endpoint constants from `1235` to `1234`:

```go
const modelsEndpoint = "http://localhost:1234/v1/models"
const chatEndpoint   = "http://localhost:1234/v1/chat/completions"
```

Rebuild with `go build -o general-arm.exe .`.

## Use another OpenAI-compatible server

The program uses the standard `/v1/models` and `/v1/chat/completions` routes with plain JSON, so any server that exposes the same routes should work after you change the host and port in the two constants. This has not been tested with servers other than LM Studio.

## Change the step limit

Edit the loop bound in `StartAIPowerShellSession`. A lower limit reduces risk; a higher one allows longer tasks.