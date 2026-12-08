---
title: "Project 2: Codex in CI and code review"
summary: "Automate a report with codex exec, wire up PR review and measure what it brings."
level: advanced
modules: [automation, cloud-review, mcp-tools, sandbox-approvals]
code: "https://learn.chatgpt.com/codex/codex-sdk"
---

The team uses Codex locally. You will now build it into the delivery cycle, with guardrails.

## Step 1: a non-interactive report

Write a `codex exec -a never -s read-only` command that summarizes a diff's risks in a fixed format (one line per file). Test it locally on three branches.

## Step 2: the CI job

Add a job that runs this report on every PR and posts the result. Store credentials in CI secrets. Check that no production secret is reachable from the runner.

> [!WARNING] Checkpoint
> The job runs with `-a never` and `read-only`. No credential appears in the repo or the logs.

## Step 3: PR review

Turn on `@codex review` for the repo, then automatic review. Write three rules in `## Code Review Rules` drawn from past incidents.

## Step 4: measure

For two weeks, log Codex's comments on each PR: real bug, false positive, or already caught by a human. Adjust the review rules accordingly.

## Step 5: go further

With the SDK (`@openai/codex-sdk`), write a small script that starts a thread on a ticket labeled “good first issue” and opens a PR for review. Keep an isolated environment and mandatory human review.
