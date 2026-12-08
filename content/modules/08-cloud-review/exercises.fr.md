## Configurer un environnement

Décrivez l'environnement cloud d'une application Spring Boot avec PostgreSQL pour les tests (Testcontainers impossible dans l'environnement).

<!-- solution -->
- Dépôt : le dépôt GitHub de l'application.
- Script d'installation : `./mvnw -q -DskipTests package` pour récupérer les dépendances.
- Accès internet : restreint aux registres (Maven Central).
- Tests : un profil qui utilise H2, puisque Testcontainers ne tourne pas.
- Secrets : aucun secret de production ; une base de test locale.

## Écrire les règles de revue

Votre équipe a subi deux incidents : une requête SQL concaténée et une migration modifiée après coup. Écrivez la section de revue correspondante.

<!-- solution -->
Sous le titre `## Code Review Rules` d'AGENTS.md :

```markdown
- Toute requête SQL construite par concaténation de chaînes est un P0.
- Toute modification d'une migration existante dans db/migration est un P0 : il faut en créer une nouvelle.
- Un correctif sans test associé est un P1.
```
