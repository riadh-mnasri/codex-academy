Update of December 16, 2026. Each entry links to the module that covers it and to the official source ([ChatGPT and Codex changelog](https://learn.chatgpt.com/docs/changelog)).

## Week of December 9 to 16, 2026

- **GPT-6.3 Astra becomes the default model** (CLI 0.177.3, December 11; 0.178.0, December 15). New chats with no configured model use it; it is also available on Amazon Bedrock and Google Vertex AI. See [module 1](/en/modules/discover).
- **`/goal` and `/persistent`** (0.178.0): run `/goal`, then send the task to work in Persistent mode; `/persistent` toggles that mode and `Tab` steers the current turn.
- **`codex exec --cloud`** (0.175.0, December 9): run a Cloud task from a script or CI, resume a Cloud thread and stream the result as JSON. The legacy `codex cloud` and `codex apply` commands are **removed**. See [module 8](/en/modules/cloud-review).
- **Codex app 26.1209** (December 10): "Collapse all projects" and quick access to recent code reviews.
- **Shared allowance** (December 14): on Plus, Pro and Business, ChatGPT and Codex usage draw from the same allowance.

## Week of December 1 to 8, 2026

- **GPT-5.6 Sol and Terra retired** (announced December 2): existing threads switch on December 23 to GPT-6.2 Sol and GPT-6.1 Terra.
- **CLI 0.174.0** (December 4): `codex --cloud` and `codex resume --cloud`, a Cloud task view, `/status` as a tabbed report.
- **CLI 0.173.0** (December 2): Mermaid and LaTeX rendering in the terminal, MCP connections shared by default, `onFailure` to block when a hook fails. See [module 6](/en/modules/mcp-tools).
- **Codex app 26.1204** (December 8) on macOS and Linux, with Windows following through the Microsoft Store.

## Across the ecosystem

- On December 7, OpenAI, Microsoft, NVIDIA and Notion published an "Interoperable Context" open letter: they commit to building agents on shared standards (MCP, AGENTS.md, Agent Skills). It is a commitment, not a specification yet.
- The next MCP specification revision is targeted for March 30, 2027.
