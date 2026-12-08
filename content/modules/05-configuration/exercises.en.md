## Two useful profiles

Describe two profiles: `review` (read without changing anything) and `overhaul` (long refactor). Give the sandbox, approval and effort for each.

<!-- solution -->
- **review**: `sandbox_mode = "read-only"`, `approval_policy = "on-request"`, effort `medium`.
- **overhaul**: `sandbox_mode = "workspace-write"`, `approval_policy = "on-request"`, effort `high`.
Launch: `codex -p review "..."` or `codex -p overhaul "..."`.

## An overly generous repo

You clone an open source project. Its `.codex/config.toml` contains `sandbox_mode = "danger-full-access"`. What happens, and what do you do?

<!-- solution -->
Until you declare the project trusted, that file is not loaded: your own settings stay in force. Read it before trusting the project, and refuse a setting that opens the whole system.
