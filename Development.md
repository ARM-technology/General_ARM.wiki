# Development

## Build and run

```bash
go run .                         # run directly
go build -o general-arm.exe .    # build an executable
go vet ./...                     # static checks
gofmt -l .                       # list files that need formatting
```

## Code conventions

- Standard library only; avoid adding dependencies unless there is a strong reason.
- Keep tools in the `tools/` package and menu logic in `cli.go`.
- Run `gofmt` before committing.

## Adding a new menu option

1. Add a line to the menu printed in `StartCLI()` in `cli.go`.
2. Add a `case` to the `switch choice` block.
3. Implement the handler as a function in `cli.go`, or as a new tool in `tools/`.
4. Update the menu table in [Usage](Usage).

## Adding a new capability for the agent

The agent currently understands one action: `<cmd>...</cmd>`. To add another (for example reading a file or fetching a URL):

1. Define a new tag in the system prompt in `StartAIPowerShellSession`.
2. Add a parser similar to `extractCommand()`.
3. Handle the new action inside the step loop and append its result to the history.
4. Document the new tag in [Agent Loop](Agent-Loop).

## Ideas for contributions

These are suggestions, not planned features:

- Ask for confirmation before running each AI command (or allow-list/deny-list rules).
- Configure the endpoint and step limit through flags or a config file.
- Add timeouts for HTTP requests and PowerShell commands.
- Truncate very large command output before sending it to the model.
- Print a message when the 10-step limit is reached.
- Add unit tests for `extractCommand()` and the model-parsing code.

## Contributing

1. Fork the repository and create a branch.
2. Make your change and run `gofmt` and `go vet ./...`.
3. Open a pull request describing what changed and why.

For larger changes, open an issue first to discuss the approach.