---
title: "AGENTS.md: the repo's instructions"
summary: "Write the rules Codex reads every session, and understand how it merges several files."
icon: PenLine
level: intermediate
minutes: 20
objectives:
  - "Know where Codex looks for AGENTS.md"
  - "Understand the merge order and AGENTS.override.md"
  - "Write a short, useful AGENTS.md"
  - "Add code review rules"
takeaways:
  - "Codex reads a global AGENTS.md (~/.codex), then one file per folder from the project root to the current folder."
  - "The file closest to the current folder comes last, so it wins."
  - "AGENTS.override.md replaces the AGENTS.md in the same folder."
  - "The default limit is 32 KiB (project_doc_max_bytes): keep it short and concrete."
---

`AGENTS.md` is a Markdown file at the repo root that tells the agent how to work in your codebase: build and test commands, conventions, known pitfalls. Codex reads it at the start of every session. Copilot and other agents read it too: it is a shared format.

> [!INTUITION] The welcome booklet
> On day one, a new colleague gets a booklet: how to run the project, naming rules, what never to touch. AGENTS.md is that booklet, read every session.

## Where Codex looks

1. **Global**: in `~/.codex` (or `CODEX_HOME`), `AGENTS.override.md` if present and non-empty, otherwise `AGENTS.md`.
2. **Project**: from the project root (usually the git root) down to the current folder. In each folder Codex takes **one** file: `AGENTS.override.md`, else `AGENTS.md`, else a name listed in `project_doc_fallback_filenames`.

Files are concatenated from the root to the current folder. The closest comes last: when rules conflict, it is the one that counts. Empty files are skipped, and assembly stops at `project_doc_max_bytes` (32 KiB by default). The result is built once per session.

```text
my-repo/
  AGENTS.md              # shared conventions
  services/payments/
    AGENTS.md            # payment-specific rules, read last
```

## What to put in it

```markdown
# AGENTS.md

## Commands
- Install: `npm ci`
- Test one file: `npm test -- path/to/test`
- Check before handing back: `npm run lint && npm test`

## Conventions
- Strict TypeScript, no `any`.
- One test per behavior, named after the expected behavior.

## Do not
- Never edit existing `migrations/`: create a new one.
- Do not add a dependency without mentioning it in the summary.
```

> [!TIP] Write for the agent, not for a hurried human
> Exact commands rather than “run the tests”. Checkable rules rather than “clean code”. If you correct Codex twice on the same point, add a line.

## AGENTS.override.md

An `AGENTS.override.md` replaces the `AGENTS.md` in the same folder. Useful for a temporary rule (a feature freeze) or a personal one (in `~/.codex`), without touching the shared file.

## Fallback names and size

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
project_doc_max_bytes = 65536
```

Raising the limit is rarely the answer: a long file dilutes the important rules. Split by folder instead.

## Code review rules

Codex's GitHub review (`@codex review`) follows a dedicated section:

```markdown
## Code Review Rules
- Flag any SQL query built by string concatenation.
- Require a test for every bug fix.
```

`/init` generates a first AGENTS.md from the repo: review it and cut anything vague.
