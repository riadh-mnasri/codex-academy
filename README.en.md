# Codex Academy

A hands-on, bilingual (French, English) course for working with **Codex**, OpenAI's coding agent: illustrated lessons, explained quizzes, a final exam, exercises with solutions, guided projects, cheat sheets and a glossary. Progress is stored in the browser, no account needed.

**Live site: [codex-academy-umber.vercel.app](https://codex-academy-umber.vercel.app)**

[Version française](README.md)

## Who it is for

Developers and tech leads who want to use Codex every day, then roll it out to a team without bad surprises: safe settings, repo instructions, automation and code review.

## Contents

8 modules, from installation to team use:

| # | Module |
|---|---|
| 01 | Discover Codex: surfaces, models, plans |
| 02 | Install and get started: CLI, sign-in, slash commands |
| 03 | Sandbox and approvals |
| 04 | AGENTS.md: the repo's instructions |
| 05 | Configure Codex: config.toml, profiles, trust |
| 06 | MCP and external tools |
| 07 | Automate: codex exec and the SDK |
| 08 | Cloud and code review |

Each module has a lesson, a 6-question explained quiz, exercises with solutions and a cheat sheet. On top of that: two guided projects (roll Codex out to a team, wire it into CI and code review), a final exam and a 20-term glossary.

Facts (commands, options, configuration keys, models) were checked against the [official Codex documentation](https://learn.chatgpt.com/codex/cli) in December 2026. Codex changes fast: check the official documentation before a decision that commits the team or a budget.

## Run locally

Requirement: Node.js 24.

```bash
npm ci
npm run dev        # http://localhost:3650
npm test           # content integrity and progress
npm run build
```

## Layout

- `content/`: modules (lesson, quiz, exercises, cheat sheet, in `fr` and `en`), projects and glossary.
- `src/lib/brand.ts`: everything that depends on the subject (name, taglines, diagram colors), to reuse the same base for another course.
- `tests/`: checks that every module is complete in both languages, internal links exist and no em dash slipped in.

Stack: Next.js 16, React 19, TypeScript, Tailwind CSS 4, deployed on Vercel.

## Disclaimer

Independent course, not affiliated with OpenAI. "Codex" and "ChatGPT" are trademarks of OpenAI.

© 2026 Riadh MNASRI. MIT License.
