## Set up an environment

Describe the cloud environment for a Spring Boot app with PostgreSQL for tests (Testcontainers cannot run in the environment).

<!-- solution -->
- Repo: the app's GitHub repo.
- Install script: `./mvnw -q -DskipTests package` to fetch dependencies.
- Internet access: restricted to registries (Maven Central).
- Tests: a profile using H2, since Testcontainers does not run.
- Secrets: no production secrets; a local test database.

## Write review rules

Your team had two incidents: a concatenated SQL query and a migration edited after the fact. Write the matching review section.

<!-- solution -->
Under the `## Code Review Rules` heading of AGENTS.md:

```markdown
- Any SQL query built by string concatenation is a P0.
- Any change to an existing migration in db/migration is a P0: create a new one.
- A fix without a matching test is a P1.
```
