---
title: "Cloud et revue de code"
summary: "Déléguer des tâches à des environnements distants et faire relire vos pull requests par Codex."
icon: Rocket
level: advanced
minutes: 20
objectives:
  - "Configurer un environnement cloud"
  - "Déléguer une tâche et récupérer le résultat"
  - "Demander une revue de PR avec @codex review"
  - "Régler la revue avec AGENTS.md"
takeaways:
  - "Un environnement cloud associe des dépôts, un script d'installation, un accès internet et des secrets."
  - "On délègue depuis l'application, le web ou le CLI (codex --cloud, codex exec --cloud)."
  - "@codex review sur une PR déclenche une revue ; seuls les problèmes P0 et P1 sont signalés."
  - "La section ## Code Review Rules d'AGENTS.md oriente la revue."
---

Certaines tâches sont longues ou parallélisables : une migration de dépendances, dix petites corrections, une exploration de piste. Le cloud de Codex les exécute dans des environnements distants pendant que vous faites autre chose.

## Un environnement

Dans les réglages de Codex, vous créez un environnement :

- **Dépôts** : GitHub (connexion requise) ou GitLab.com. GitHub Enterprise Server n'est pas pris en charge.
- **Script d'installation** : ce qu'il faut pour que le projet compile et que les tests tournent (`npm ci`, `./gradlew build`).
- **Accès internet** : complet, ou restreint à une liste de domaines (par exemple les registres de paquets).
- **Secrets** : variables d'environnement, secrets réseau limités à des domaines, coffre personnel.

> [!TIP] Commencez fermé
> Un accès internet restreint aux registres de paquets suffit à la plupart des projets. Ouvrez plus seulement quand une tâche échoue pour cette raison.

## Déléguer

Depuis l'application ou le web (**Work in > Cloud**), depuis le mobile, ou depuis le terminal :

```bash
codex --cloud "Monte la version de Jackson et corrige les tests cassés"
codex resume --cloud      # reprendre une tâche cloud dans le terminal
codex exec --cloud "Mets à jour le changelog" --json   # depuis un script ou la CI
```

`codex --cloud` et `codex resume --cloud` sont arrivés avec la version 0.174.0 (4 décembre 2026). Depuis la 0.175.0 (9 décembre 2026), `codex exec --cloud` lance une tâche cloud depuis un script et renvoie le résultat en JSON ; les anciennes commandes `codex cloud` et `codex apply` ont été supprimées. Suivez et récupérez les tâches depuis l'application, le web ou `codex resume --cloud`. En entreprise, la délégation peut aussi passer par Slack ou Teams si l'administrateur l'a activée.

## La revue de pull request

Sur GitHub, commentez une PR :

```text
@codex review
```

Codex réagit, analyse les changements et publie une revue. Il ne signale que les problèmes **P0 et P1** : l'objectif est de trouver les vrais défauts, pas de commenter le style. `@codex security review` lance une revue de sécurité (aperçu de recherche).

Pour une revue **automatique** de chaque PR, activez-la dans les réglages de revue de Codex (il faut les droits push ou admin sur le dépôt).

> [!INTUITION] Un relecteur de plus, pas le seul
> Codex attrape des oublis qu'un humain pressé laisse passer (une erreur non gérée, un cas limite). Il ne connaît pas le contexte métier de la décision : la revue humaine reste nécessaire.

## Orienter la revue

```markdown
## Code Review Rules
- Toute requête SQL doit être paramétrée.
- Un correctif de bug sans test associé est un problème P1.
- Ignorer les fichiers générés dans gen/.
```

Ces règles, dans `AGENTS.md`, s'appliquent à `@codex review`. Gardez-les courtes et vérifiables, comme le reste du fichier.

## Revue locale

Avant même d'ouvrir la PR, `/review` dans le CLI ou `codex review` relit vos changements locaux. C'est la boucle la plus rapide : corriger avant que quelqu'un d'autre ne relise.
