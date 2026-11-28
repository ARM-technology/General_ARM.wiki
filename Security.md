# Security

General ARM gives a language model the ability to run PowerShell on your computer. Treat it like giving a script-writing assistant direct access to your terminal.

## What can go wrong

- **No confirmation.** In agent mode every `<cmd>` is executed immediately.
- **Full user permissions.** Commands run with the same rights as the user who launched the program. If that is an administrator, the model has administrator rights.
- **Model mistakes.** Models can misunderstand requests, hallucinate commands, or pick destructive options (deleting files, stopping services, changing settings).
- **Prompt injection.** Command output is sent back to the model. If a command prints text from an untrusted source (a downloaded file, a web page, an email), that text could try to instruct the model to run something else.

## Recommendations

1. Run it in a **virtual machine** or a dedicated test user account while evaluating it.
2. **Never run it as Administrator** unless you fully understand the consequences.
3. Start with **read-only goals** (list, inspect, measure) before allowing changes.
4. Keep **backups** of anything you care about.
5. Watch the `[AI Command #N]` lines as they print and stop the program (`Ctrl+C`) if something looks wrong.
6. Use a capable model. Weak models are more likely to produce unsafe or nonsensical commands.
7. Avoid asking the agent to process content from sources you do not trust.

## Local only

General ARM talks to LM Studio on `localhost`. Your prompts and command output do not leave your machine unless you change the endpoint to a remote server.

## Reporting a vulnerability

Please do not open a public issue for security problems. Contact the maintainers privately through the repository's GitHub profile.