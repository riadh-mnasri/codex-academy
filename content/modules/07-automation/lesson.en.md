---
title: "Automate: codex exec and the SDK"
summary: "Run Codex without a UI, in a script or CI, then build it into your own tools with the SDK."
icon: Workflow
level: advanced
minutes: 25
objectives:
  - "Use codex exec non-interactively"
  - "Pick sandbox and approvals for CI"
  - "Resume a non-interactive run"
  - "Drive Codex from TypeScript or Python with the SDK"
takeaways:
  - "codex exec (alias e) runs a task without a UI and returns at the end."
  - "In CI: -a never, the narrowest sandbox and a disposable runner."
  - "codex exec resume picks up a previous run."
  - "The SDK (@openai/codex-sdk, openai-codex) starts threads and reads the final response from your code."
---

Once you have found the right settings interactively, you want to replay them automatically: a daily report, a lint fix, a PR summary.

## codex exec

```bash
codex exec "Summarize in five bullets the changes since the last tag"
codex e -s read-only -a never "List the TODOs in src/ with their file"
```

`codex exec` (alias `e`) runs the task, shows progress and exits. The same options as interactive mode apply: `-m`, `-s`, `-a`, `-p`, `-c`, `-C`.

> [!TIP] Write the task like a contract
> An `exec` result is read by a script or a hurried human. Ask for a precise format (“one line per file, format `path: issue`”) and a clear output on failure.

## In CI

```yaml
# Example GitHub Actions job (adapt it)
- name: Codex report
  run: codex exec -a never -s read-only "Summarize the risks of this diff: $(git diff origin/main --stat)"
```

The safety rules of automation:

1. **Nobody to approve**: `-a never`.
2. **The narrowest sandbox**: `read-only` for a report, `workspace-write` for a fix.
3. **A disposable runner**, with no production secrets.
4. **Credentials in CI secrets**, never in the repo.
5. **Human review** before merge: the agent opens a PR, it does not push to `main`.

## Resume and fork

`codex exec` can resume (`resume`) or fork (`fork`) a run. Since version 0.171.0 (November 20, 2026), `codex exec --remote <ADDRESS>` targets a remote server.

## The SDK

To build Codex into your tools (an internal bot, a ticketing platform), the SDK exposes the same capabilities from code.

TypeScript (`npm install @openai/codex-sdk`):

```ts
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run("Add a test for the empty cart and run npm test");
console.log(result.finalResponse);
```

Python (`pip install openai-codex`):

```python
from openai_codex import Codex

codex = Codex()
thread = codex.thread_start()
result = thread.run("Explain this repo's architecture")
print(result.final_response)
```

An async version (`AsyncCodex`) exists in Python. For a full client (auth, history, approvals, streamed events), the docs point to the Codex app server.

> [!WARNING] Check the names before coding
> SDKs change quickly: confirm exact class and method names on the [SDK page](https://learn.chatgpt.com/codex/codex-sdk) before integrating them.
