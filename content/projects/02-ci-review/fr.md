---
title: "Projet 2 : Codex dans la CI et la revue de code"
summary: "Automatiser un rapport avec codex exec, brancher la revue de PR et mesurer ce qu'elle apporte."
level: advanced
modules: [automation, cloud-review, mcp-tools, sandbox-approvals]
code: "https://learn.chatgpt.com/codex/codex-sdk"
---

L'équipe utilise Codex en local. Vous allez maintenant l'intégrer au cycle de livraison, avec des garde-fous.

## Étape 1 : un rapport non interactif

Écrivez une commande `codex exec -a never -s read-only` qui résume les risques d'un diff dans un format fixe (une ligne par fichier). Testez-la en local sur trois branches.

## Étape 2 : le job de CI

Ajoutez un job qui exécute ce rapport sur chaque PR et publie le résultat. Stockez les identifiants dans les secrets de la CI. Vérifiez qu'aucun secret de production n'est accessible au runner.

> [!WARNING] Point de contrôle
> Le job tourne avec `-a never` et `read-only`. Aucun identifiant n'apparaît dans le dépôt ni dans les logs.

## Étape 3 : la revue de PR

Activez `@codex review` sur le dépôt, puis la revue automatique. Écrivez trois règles dans `## Code Review Rules` tirées d'incidents passés.

## Étape 4 : mesurer

Pendant deux semaines, notez pour chaque PR les remarques de Codex : vraie erreur, faux positif, ou déjà vu par un humain. Ajustez les règles de revue en conséquence.

## Étape 5 : aller plus loin

Avec le SDK (`@openai/codex-sdk`), écrivez un petit script qui démarre un fil sur un ticket étiqueté « bon premier ticket », et ouvre une PR à relire. Gardez un environnement isolé et une relecture humaine obligatoire.
