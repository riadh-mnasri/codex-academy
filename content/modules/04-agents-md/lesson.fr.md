---
title: "AGENTS.md : les consignes du dépôt"
summary: "Écrire les règles que Codex lit à chaque session, et comprendre comment il assemble plusieurs fichiers."
icon: PenLine
level: intermediate
minutes: 20
objectives:
  - "Savoir où Codex cherche AGENTS.md"
  - "Comprendre l'ordre de fusion et le rôle d'AGENTS.override.md"
  - "Écrire un AGENTS.md utile et court"
  - "Ajouter des règles de revue de code"
takeaways:
  - "Codex lit un AGENTS.md global (~/.codex), puis un fichier par dossier de la racine du projet jusqu'au dossier courant."
  - "Le fichier le plus proche du dossier courant passe en dernier, donc l'emporte."
  - "AGENTS.override.md remplace l'AGENTS.md du même dossier."
  - "La limite par défaut est 32 Kio (project_doc_max_bytes) : soyez bref et concret."
---

`AGENTS.md` est un fichier Markdown à la racine du dépôt qui dit à l'agent comment travailler chez vous : commandes de build et de test, conventions, pièges connus. Codex le lit au début de chaque session. Copilot et d'autres agents le lisent aussi : c'est un format partagé.

> [!INTUITION] Le livret d'accueil
> Le premier jour, un nouveau collègue reçoit un livret : comment lancer le projet, les règles de nommage, ce qu'il ne faut surtout pas toucher. AGENTS.md est ce livret, lu à chaque session.

## Où Codex cherche

1. **Global** : dans `~/.codex` (ou `CODEX_HOME`), `AGENTS.override.md` s'il existe et n'est pas vide, sinon `AGENTS.md`.
2. **Projet** : de la racine du projet (en général la racine git) jusqu'au dossier courant. Dans chaque dossier, Codex prend **un seul** fichier : `AGENTS.override.md`, sinon `AGENTS.md`, sinon un nom listé dans `project_doc_fallback_filenames`.

Les fichiers sont concaténés de la racine vers le dossier courant. Le plus proche arrive en dernier : en cas de contradiction, c'est lui qui compte. Les fichiers vides sont ignorés, et l'assemblage s'arrête à `project_doc_max_bytes` (32 Kio par défaut). L'ensemble est construit une fois par session.

```text
mon-repo/
  AGENTS.md              # conventions communes
  services/paiement/
    AGENTS.md            # règles propres au paiement, lues en dernier
```

## Ce qu'il faut y mettre

```markdown
# AGENTS.md

## Commandes
- Installer : `npm ci`
- Tester un fichier : `npm test -- chemin/du/test`
- Vérifier avant de rendre la main : `npm run lint && npm test`

## Conventions
- TypeScript strict, pas de `any`.
- Un test par comportement, nommé d'après le comportement attendu.

## À ne pas faire
- Ne jamais modifier `migrations/` existantes : en créer une nouvelle.
- Ne pas ajouter de dépendance sans le signaler dans le résumé.
```

> [!TIP] Écrire pour l'agent, pas pour un humain pressé
> Des commandes exactes plutôt que « lance les tests ». Des règles vérifiables plutôt que « code propre ». Si vous corrigez Codex deux fois sur le même point, ajoutez une ligne.

## AGENTS.override.md

Un `AGENTS.override.md` remplace l'`AGENTS.md` du même dossier. Utile pour une consigne temporaire (un gel de fonctionnalités) ou personnelle (dans `~/.codex`), sans toucher au fichier partagé.

## Noms de repli et taille

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
project_doc_max_bytes = 65536
```

Augmenter la limite est rarement la bonne réponse : un fichier long dilue les règles importantes. Découpez plutôt par dossier.

## Règles de revue de code

La revue GitHub de Codex (`@codex review`) suit une section dédiée :

```markdown
## Code Review Rules
- Signaler toute requête SQL construite par concaténation.
- Exiger un test pour chaque correctif de bug.
```

`/init` génère un premier AGENTS.md à partir du dépôt : relisez-le et coupez ce qui est vague.
