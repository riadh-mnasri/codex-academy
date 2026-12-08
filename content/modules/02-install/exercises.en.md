## Your first lap

On a small personal project:

1. Install the CLI and sign in.
2. Ask for an explanation of the architecture.
3. Ask for a test for an edge case, with the test command to run.
4. Review the diff and commit.

Note what Codex did without asking, and what it asked approval for.

<!-- solution -->
You should get a passing test and a diff limited to the test file. If Codex changed production code, your request was not precise enough: add “do not change production code”. Approval prompts depend on your policy (next module).

## Diagnose a session

Codex seems to use a different model than expected and refuses to write outside the current folder. Which commands do you run to understand?

<!-- solution -->
`/status` to see the model, approval policy, sandbox mode and working folder. `/model` to switch model. `/permissions` to adjust what Codex may do. Writing outside the folder depends on the sandbox (module 3): `--add-dir` or `writable_roots` to allow it.
