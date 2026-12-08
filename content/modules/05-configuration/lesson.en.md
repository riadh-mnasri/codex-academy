---
title: "Configure Codex"
summary: "config.toml, profiles, project configuration and command-line options: set Codex up once."
icon: Wrench
level: intermediate
minutes: 20
objectives:
  - "Know where configuration files live"
  - "Set model, effort, sandbox and approvals"
  - "Create profiles for different uses"
  - "Understand project configuration and trust"
takeaways:
  - "User configuration is ~/.codex/config.toml; CODEX_HOME moves that folder."
  - "A project .codex/config.toml is loaded only if the project is marked trusted."
  - "Profiles bundle settings, selected with --profile (-p)."
  - "A command-line option (-c key=value) wins for the session."
---

Typing `-m`, `-s` and `-a` at every launch gets old fast. `config.toml` sets your defaults.

## Locations

| File | Scope |
|---|---|
| `~/.codex/config.toml` | Your personal settings, all projects |
| `.codex/config.toml` in the repo | Project settings, **only if the project is trusted** |

`CODEX_HOME` moves the `~/.codex` folder. Some sensitive settings (model provider, notifications, profile, telemetry) are accepted only in the user configuration: a repo cannot impose them.

> [!WARNING] Why trust matters
> A repo cloned from the internet could ship a `.codex/config.toml` that widens the sandbox. Codex loads it only for projects you declared trusted (`projects.<path>.trust_level`).

## A starter config.toml

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
```

## Profiles

A profile bundles settings for one use: read-only review, long work with high effort, and so on. Pick it at launch with `--profile` (`-p`). The docs describe profiles as named configuration files in `CODEX_HOME`; a project `.codex/config.toml` ignores the `profile` and `profiles` keys.

```bash
codex -p review "review the current branch"
```

## Override for a session

```bash
codex -c model_reasoning_effort=high "find the memory leak"
codex -m gpt-6.2-astra -s read-only "explain this module"
codex -C ../other-project "run the tests"
```

`-c key=value` changes any key for the session, `-C` (`--cd`) changes the working folder. Precedence is simple: the command line beats the profile, which beats `config.toml`.

> [!TIP] Check the effect
> After each change, `/status` shows the value actually in use. It is the reflex to have when Codex does not behave as expected.

## Named permissions (beta)

A newer configuration describes permission profiles: `:read-only`, `:workspace`, `:danger-full-access` or your own `[permissions.<name>]` tables, selected with `default_permissions`. Do not combine them with `sandbox_mode`: it is one or the other.

Full reference: [config.toml](https://learn.chatgpt.com/codex/config-file/config-reference).
