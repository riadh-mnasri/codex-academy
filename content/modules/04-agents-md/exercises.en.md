## Rewrite a vague AGENTS.md

Improve this file:

```markdown
Please code well. Tests matter.
Respect the architecture. Be careful with the database.
```

<!-- solution -->
```markdown
### Commands
- Tests: `./gradlew test`; one test: `./gradlew test --tests TestName`
- Before handing back: `./gradlew check`

### Architecture
- The domain (`src/main/kotlin/domain`) depends on no framework.

### Database
- Never edit an existing Flyway migration: add a new one.
```
Each vague sentence becomes a command or a checkable rule.

## Organize a monorepo

A monorepo holds `web/` (Next.js) and `api/` (Spring Boot). Where do you put the instructions, and what goes in each file?

<!-- solution -->
- Root `AGENTS.md`: shared rules (commits, PRs, do not touch `infra/` without saying so).
- `web/AGENTS.md`: `npm ci`, `npm test`, React conventions.
- `api/AGENTS.md`: `./mvnw test`, hexagonal architecture.
When Codex works in `api/`, it reads the root then `api/AGENTS.md`, which wins on conflict.
