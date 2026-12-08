## Deux profils utiles

Décrivez deux profils : `revue` (relire sans rien modifier) et `chantier` (refonte longue). Donnez pour chacun le sandbox, l'approbation et l'effort.

<!-- solution -->
- **revue** : `sandbox_mode = "read-only"`, `approval_policy = "on-request"`, effort `medium`.
- **chantier** : `sandbox_mode = "workspace-write"`, `approval_policy = "on-request"`, effort `high`.
Lancement : `codex -p revue "..."` ou `codex -p chantier "..."`.

## Un dépôt trop généreux

Vous clonez un projet open source. Son `.codex/config.toml` contient `sandbox_mode = "danger-full-access"`. Que se passe-t-il, et que faites-vous ?

<!-- solution -->
Tant que vous n'avez pas déclaré le projet de confiance, ce fichier n'est pas chargé : vos réglages restent en vigueur. Lisez-le avant de faire confiance au projet, et refusez un réglage qui ouvre tout le système.
