---
title: "Cloud and code review"
summary: "Delegate tasks to remote environments and have Codex review your pull requests."
icon: Rocket
level: advanced
minutes: 20
objectives:
  - "Set up a cloud environment"
  - "Delegate a task and collect the result"
  - "Ask for a PR review with @codex review"
  - "Steer the review with AGENTS.md"
takeaways:
  - "A cloud environment combines repos, an install script, internet access and secrets."
  - "You delegate from the app, the web or the CLI (codex --cloud, codex exec --cloud)."
  - "@codex review on a PR starts a review; only P0 and P1 issues are flagged."
  - "The ## Code Review Rules section of AGENTS.md steers the review."
---

Some tasks are long or parallelizable: a dependency migration, ten small fixes, exploring an idea. Codex cloud runs them in remote environments while you do something else.

## An environment

In Codex settings you create an environment:

- **Repos**: GitHub (connection required) or GitLab.com. GitHub Enterprise Server is not supported.
- **Install script**: what the project needs to build and run tests (`npm ci`, `./gradlew build`).
- **Internet access**: full, or restricted to a list of domains (for example package registries).
- **Secrets**: environment variables, network secrets limited to domains, a personal vault.

> [!TIP] Start closed
> Internet access restricted to package registries is enough for most projects. Open more only when a task fails for that reason.

## Delegate

From the app or the web (**Work in > Cloud**), from mobile, or from the terminal:

```bash
codex --cloud "Bump Jackson and fix the broken tests"
codex resume --cloud      # resume a cloud task in the terminal
codex exec --cloud "Update the changelog" --json   # from a script or CI
```

`codex --cloud` and `codex resume --cloud` shipped with version 0.174.0 (December 4, 2026). Since 0.175.0 (December 9, 2026), `codex exec --cloud` runs a Cloud task from a script and streams the result as JSON; the legacy `codex cloud` and `codex apply` commands were removed. Follow and retrieve tasks from the app, the web or `codex resume --cloud`. In companies, delegation can also go through Slack or Teams if the admin enabled it.

## Pull request review

On GitHub, comment on a PR:

```text
@codex review
```

Codex reacts, analyzes the changes and posts a review. It flags only **P0 and P1** issues: the goal is to find real defects, not to comment on style. `@codex security review` runs a security review (research preview).

For an **automatic** review of every PR, turn it on in Codex review settings (you need push or admin rights on the repo).

> [!INTUITION] One more reviewer, not the only one
> Codex catches slips a hurried human misses (an unhandled error, an edge case). It does not know the business context of the decision: human review is still needed.

## Steer the review

```markdown
## Code Review Rules
- Every SQL query must be parameterized.
- A bug fix without a matching test is a P1 issue.
- Ignore generated files in gen/.
```

These rules, in `AGENTS.md`, apply to `@codex review`. Keep them short and checkable, like the rest of the file.

## Local review

Even before opening the PR, `/review` in the CLI or `codex review` reviews your local changes. It is the fastest loop: fix before anyone else reviews.
