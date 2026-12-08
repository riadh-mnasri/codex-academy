## A daily report

Write the command for a daily report listing yesterday's changed files and possible risks, without changing anything.

<!-- solution -->
```bash
codex exec -a never -s read-only "List files changed since yesterday (git log --since=yesterday --name-only). For each, one line: path, possible risk. End with OK if there is no risk."
```
Read only, no approvals possible, output format imposed.

## An internal bot

Your team wants a bot that takes a request in an internal tool and returns a proposed fix. Which building blocks do you use and which limits do you set?

<!-- solution -->
The SDK (`@openai/codex-sdk` or `openai-codex`) to start one thread per request and read `finalResponse`. Limits: an isolated environment per task, `workspace-write` without network, no production secrets, and a PR to review rather than an automatic deploy.
