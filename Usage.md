# Usage

## Main menu

```
==========================================
 Active Model: [None Selected]
==========================================
 [1] List & Select LM Studio Model
 [2] Execute PowerShell Command (Manual)
 [3] AI PowerShell Agent (Interactive)
 [0] Exit
```

The header shows the currently active model. Typing `exit` or `quit` at the menu also closes the program.

## Option 1: List and select a model

Queries LM Studio for the loaded models and prints a numbered list. Enter a number to select a model, or `0` to cancel (the previous selection is kept).

Possible messages:

- Connection error: LM Studio is not running or not listening on the expected port.
- `No models loaded in LM Studio.`: load a model in LM Studio first.
- `Invalid selection.`: the input was not a valid number in the list.

## Option 2: Manual PowerShell command

Prompts for one PowerShell command, runs it, and prints the output between separators. No model is involved, so no model selection is needed.

```
PS Command > Get-Date
```

An empty command is rejected.

## Option 3: AI PowerShell agent

Starts an interactive session with the selected model. **You must select a model with option 1 first**, otherwise the session refuses to start.

- Type a goal or instruction at the `You >` prompt.
- The model may run several commands to reach the goal. Each one is printed as `[AI Command #N]` followed by its output.
- When the model replies without a command, its answer is printed as `AI > ...`.
- Type `back` or `exit` to return to the main menu.

Conversation history is kept for the whole session, so follow-up questions can refer to earlier results. It is cleared when you leave the session.

### Tips for good results

- State a clear, specific goal.
- Prefer read-only requests (listing, inspecting, measuring) until you trust your model.
- If the model keeps failing to follow the format, try a larger or better instruction-tuned model. See [Troubleshooting](Troubleshooting).

## Option 0: Exit

Closes the program.