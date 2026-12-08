## Pick the surface

For each situation, pick the best surface: CLI, IDE extension, cloud or GitHub.

1. Fix a test while coding in VS Code.
2. Run a long migration while you are in a meeting.
3. Get feedback on a colleague's PR.
4. Explore an unknown repo on a server over SSH.

<!-- solution -->
1. **IDE extension**: you stay in the editor with the open file as context.
2. **Cloud**: the task runs in a remote environment, you review it later.
3. **GitHub**: `@codex review` on the PR.
4. **CLI**: only the terminal is available, and the CLI is at home there.

## Write a good first task

Rewrite the request “improve the billing module” so an agent can complete it and you can check the result.

<!-- solution -->
Example: “In `billing/invoice.ts`, the loyalty discount is applied twice when the cart contains a subscription. First write a test that reproduces the case, fix the calculation, then run `npm test -- billing`. Do not change the public API.”

It names the file, the symptom, the method (test first), the check command and a limit.
