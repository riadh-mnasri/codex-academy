## Set it for each situation

Give the sandbox and approval policy for:

1. A security audit of a client repo you must not change.
2. Your daily work on your project.
3. A CI job that fixes lint and opens a PR, in a disposable runner.
4. A migration that must install packages from the internet.

<!-- solution -->
1. `read-only` + `on-request` (or `never` if you want no prompts).
2. `workspace-write` + `on-request`.
3. `workspace-write` + `never`: nobody can approve, writes limited to the cloned repo.
4. `workspace-write` + `on-request` with `network_access = true` during the migration, or approval case by case.

## Spot the danger

A colleague shares this command on the wiki: `codex --yolo "clean up old files on the server"`, to run on the staging machine. What do you answer?

<!-- solution -->
`--yolo` removes the sandbox and approvals: Codex can delete anything without asking. On a shared machine holding secrets, that is out. Suggest `workspace-write` + `on-request` in the relevant folder, a precise list of files to delete, and a review before running.
