---
title: "Sandbox and approvals"
summary: "The two settings that decide what Codex can do on its own: the sandbox and the approval policy."
icon: ShieldCheck
level: intermediate
minutes: 20
objectives:
  - "Tell the sandbox (what is possible) from approvals (what is asked)"
  - "Choose between read-only, workspace-write and danger-full-access"
  - "Choose between on-request and never"
  - "Know when --yolo is acceptable"
takeaways:
  - "The sandbox technically limits what commands can touch; the approval policy decides when Codex asks you."
  - "workspace-write + on-request is the right default for daily work."
  - "Network is off by default in workspace-write; network_access opens it explicitly."
  - "--yolo removes sandbox and approvals: only in an isolated, disposable environment."
---

An agent that runs commands can do good (run the tests) or harm (delete a folder, send data over the network). Codex separates two questions.

> [!INTUITION] The walls and the bouncer
> The **sandbox** is the walls: what commands can physically reach (files, network). The **approval policy** is the bouncer: when Codex must ask before acting. You set both.

## Sandbox modes

| Mode | Files | Use |
|---|---|---|
| `read-only` | Read only | Explore, explain, audit |
| `workspace-write` | Write in the working folder (and added folders) | Daily work: edit and test |
| `danger-full-access` | The whole system | Rarely, on a dedicated machine |

On the command line: `--sandbox` (`-s`), for example `codex -s read-only "audit this module"`. In `config.toml`: `sandbox_mode = "workspace-write"`.

In `workspace-write` you tune the details:

```toml
[sandbox_workspace_write]
network_access = false          # network stays off by default
writable_roots = ["/tmp/build"] # extra writable folders
```

For a one-off extra folder: `--add-dir ../shared-lib`.

## Approval policy

| Value | Behavior |
|---|---|
| `on-request` | Codex works within the sandbox and asks you when it wants to go beyond |
| `never` | Codex never asks: anything beyond the sandbox fails |

On the command line: `--ask-for-approval` (`-a`). A `granular` form in `config.toml` fine-tunes some kinds of requests. Do not use the old values `untrusted` and `on-failure`: the first is no longer supported, the second is deprecated.

> [!TIP] The right default
> `workspace-write` + `on-request`: Codex edits and tests freely in the project, and asks for everything else (network, outside files). `/permissions` changes this during a session.

## Risky shortcuts

- `--approve-for-me` (alias `--not-so-yolo`): on-request approvals plus `workspace-write`.
- `--yolo` (`--dangerously-bypass-approvals-and-sandbox`): **no** sandbox, **no** approvals. The docs reserve it for hardened environments.

> [!WARNING] When to use --yolo
> In a disposable container, with no secrets, no production access, and a repo you can clone again. Never on your laptop with your SSH keys and cloud credentials.

## In automation

In CI nobody is there to approve. Combine `-a never` with the narrowest sandbox that allows the task, for example `codex exec -a never -s read-only "summarize the changes"` for a report, or `workspace-write` if Codex must fix files in an isolated runner.

## Read what is actually active

`/status` shows the sandbox mode and the policy in effect. Check it when a behavior surprises you: a profile or a project `config.toml` may have changed the value.
