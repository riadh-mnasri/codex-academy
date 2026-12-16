---
title: "Discover Codex"
summary: "What Codex is, where it runs, which models it uses and which plans include it."
icon: Compass
level: beginner
minutes: 15
objectives:
  - "Explain what a coding agent like Codex does"
  - "Place the surfaces: CLI, IDE extension, app, cloud"
  - "Pick a model and a reasoning level"
  - "Know which plans give access to Codex"
takeaways:
  - "Codex is an agent: it reads the repo, edits files and runs commands until the goal is reached."
  - "The same agent runs in the CLI, the IDE, the ChatGPT app and the cloud."
  - "Pick the model with /model or --model; reasoning effort ranges from low to ultra depending on the model."
  - "Codex is included in ChatGPT plans; with an API key you keep the CLI, SDK and IDE, without the cloud features."
---

Codex is OpenAI's coding agent. You give it a task in plain language (“fix the failing test in `billing/`”) and it works in your repository: it reads files, proposes or applies changes, runs commands, then hands back with a summary.

> [!INTUITION] A very fast junior developer, under supervision
> Codex can read a lot of code quickly and run commands. It does not know your conventions until you write them down, and it acts within the limits you set: a sandbox and an approval policy.

## The coding agent loop

1. You describe the expected result and, ideally, how to check it.
2. Codex explores: it reads the tree, opens the relevant files, searches for usages.
3. It acts: it edits files and runs commands (tests, lint, build).
4. It observes the result and repeats until the goal is met.
5. It summarizes what it did. You review the diff.

That is the difference with plain completion: the agent chains several actions and uses feedback (a red test, a compile error) to correct its course.

## The surfaces

| Surface | What for |
|---|---|
| **CLI** (`codex`) | Work in the terminal, close to the repo and the tools |
| **IDE extension** | VS Code, Cursor, Windsurf (extension `openai.chatgpt`), with integrations for Xcode and JetBrains |
| **ChatGPT app** | Start and follow tasks, local or in the cloud |
| **Cloud** | Delegate a long task to a remote environment and collect the result |
| **GitHub** | Ask for a PR review with `@codex review` |

They all share the same logic: a task, a context, permissions, a result to review.

## Models

In late 2026, Codex offers among others `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-astra` and `gpt-6-luna`. Without an explicit choice, the client uses the recommended model. Switch with `/model` in the CLI or `--model` (`-m`) at launch.

**Reasoning effort** sets how long the model thinks before acting: `low`, `medium`, `high`, `xhigh`, `max`, `ultra`, depending on what the model supports. More effort gives better results on hard tasks but costs time and usage.

> [!TIP] Rule of thumb
> Medium effort for everyday tasks, high effort for a subtle bug or a refactor. Do not raise effort to make up for a vague request: clarify the request first.

Older models are retired regularly. GPT-5.6 Sol and Terra left the picker on December 2, 2026; threads using them switch automatically from December 23 to GPT-6.2 Sol and GPT-6.1 Terra. Since CLI 0.177.3 (December 11, 2026), **GPT-6.3 Astra** is the default model when none is configured; it is also offered on Amazon Bedrock and Google Vertex AI. Release 0.178.0 adds `/goal` and `/persistent` for long tasks in Persistent mode.

## Plans

Codex is included in ChatGPT plans (Plus, Pro, Business, Edu, Enterprise, with different usage limits). You can also sign in with an API key: the CLI, the SDK and the IDE extension then work, billed at API rates, but not cloud features such as GitHub review.

> [!WARNING] Details change fast
> Models, limits and plans change every month. Check the [models page](https://learn.chatgpt.com/codex/models) and the [changelog](https://learn.chatgpt.com/codex/changelog) before a team decision.
