## Réécrire un AGENTS.md vague

Améliorez ce fichier :

```markdown
Merci de bien coder. Les tests sont importants.
Respecte l'architecture. Fais attention à la base de données.
```

<!-- solution -->
```markdown
### Commandes
- Tests : `./gradlew test` ; un seul test : `./gradlew test --tests NomDuTest`
- Avant de rendre la main : `./gradlew check`

### Architecture
- Le domaine (`src/main/kotlin/domain`) ne dépend d'aucun framework.

### Base de données
- Ne jamais modifier une migration Flyway existante : en ajouter une.
```
Chaque phrase vague devient une commande ou une règle vérifiable.

## Organiser un monorepo

Un monorepo contient `web/` (Next.js) et `api/` (Spring Boot). Où placez-vous les consignes, et que met-on dans chaque fichier ?

<!-- solution -->
- `AGENTS.md` à la racine : règles communes (commits, PR, ne pas toucher à `infra/` sans le dire).
- `web/AGENTS.md` : `npm ci`, `npm test`, conventions React.
- `api/AGENTS.md` : `./mvnw test`, architecture hexagonale.
Quand Codex travaille dans `api/`, il lit la racine puis `api/AGENTS.md`, qui l'emporte en cas de conflit.
