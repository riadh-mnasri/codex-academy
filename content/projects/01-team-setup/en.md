---
title: "Project 1: roll Codex out to a team"
summary: "Install Codex, write the repo's AGENTS.md, set safe defaults and share them with the team."
level: intermediate
modules: [discover, install, sandbox-approvals, agents-md, configuration]
code: "https://learn.chatgpt.com/codex/cli"
---

You are the tech lead. The team wants to use Codex on the main repo, with no bad surprises. This project lays the foundations.

## Step 1: install and check

Install the CLI (`npm install -g @openai/codex`), sign in, then run `/status`. Note the default model, sandbox and approval policy.

> [!TIP] Checkpoint
> `codex login status` shows a valid sign-in, and `/status` shows `workspace-write` and `on-request`.

## Step 2: write AGENTS.md

Run `/init`, then rewrite the file: exact install, test and lint commands, three checkable conventions, three don'ts. Add a `## Code Review Rules` section with your two most important rules.

## Step 3: split by folder

If the repo holds several apps, move each app's rules into an `AGENTS.md` in its folder. Check by launching Codex from a subfolder and asking it to quote the rules it applies.

## Step 4: set the defaults

Write a reference `config.toml` (model, medium effort, `workspace-write`, `on-request`, network off) and two profiles: `review` read-only and `overhaul` with high effort. Document them in the team README.

## Step 5: a first real ticket

Pick a small ticket. Write the task with file, symptom, method and check command. Review the diff, then have a colleague review the PR. Note what had to be fixed and add a line to AGENTS.md if it is a lasting rule.
