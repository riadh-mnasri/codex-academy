---
title: "Install and get started"
summary: "Install the CLI, sign in, run a first task and learn the basic commands."
icon: Terminal
level: beginner
minutes: 15
objectives:
  - "Install and update the Codex CLI"
  - "Sign in with ChatGPT or an API key"
  - "Complete a first task end to end"
  - "Use /init, /status, /model and /review"
takeaways:
  - "npm install -g @openai/codex or the official install script installs the CLI."
  - "On the first codex launch, pick “Sign in with ChatGPT”; codex login status checks the sign-in."
  - "/init creates a starter AGENTS.md, /status shows the session configuration."
  - "Always review the diff before committing."
---

## Install the CLI

Two official methods:

```bash
# With npm (Node.js required)
npm install -g @openai/codex

# macOS and Linux: the install script published by OpenAI
# (same command to update, see the CLI page of the docs)
```

The script is on the [CLI page](https://learn.chatgpt.com/codex/cli). As with any downloaded script, read it before running it. With npm you can pin a version, for example `npm install -g @openai/codex@0.178.0` (release of December 15, 2026).

## Sign in

Go to a project and run `codex`. On first launch, pick **Sign in with ChatGPT** (or another offered method, such as an API key). Then:

```bash
codex login status   # who is signed in, and how
codex logout         # removes stored credentials
```

> [!WARNING] An API key is a secret
> Never paste it into a file in the repo. Use the ChatGPT sign-in or an environment variable defined outside the project.

## A first task

```bash
cd my-project
codex "Explain this repo's architecture in ten lines, then list the test commands"
```

Codex reads the repo and answers. Follow up with a real change, small and checkable:

```text
Add a test for the empty cart case in cart.test.ts,
then run npm test -- cart. Do not change production code.
```

You can attach an image (an error screenshot, a mockup) with `--image` (`-i`), and allow web search with `--search`.

## Useful slash commands

| Command | Role |
|---|---|
| `/init` | Creates a starter `AGENTS.md` from the repo |
| `/status` | Shows the session configuration (model, permissions, folder) |
| `/permissions` | Chooses what Codex may do without asking |
| `/model` | Changes the model and reasoning effort |
| `/review` | Has Codex review your changes |

## Resume a session

```bash
codex resume --last      # resume the latest session
codex resume <id>        # resume a given session
codex fork               # branch off an existing session
```

> [!TIP] The loop that works
> Small task, check criterion, diff review, commit. Then the next one. One session per topic avoids mixing contexts.
