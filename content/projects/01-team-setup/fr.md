---
title: "Projet 1 : équiper une équipe avec Codex"
summary: "Installer Codex, écrire l'AGENTS.md du dépôt, fixer des réglages sûrs et les partager avec l'équipe."
level: intermediate
modules: [discover, install, sandbox-approvals, agents-md, configuration]
code: "https://learn.chatgpt.com/codex/cli"
---

Vous êtes tech lead. L'équipe veut utiliser Codex sur le dépôt principal, sans mauvaise surprise. Ce projet vous fait poser les fondations.

## Étape 1 : installer et vérifier

Installez le CLI (`npm install -g @openai/codex`), connectez-vous, puis lancez `/status`. Notez le modèle, le sandbox et la politique d'approbation par défaut.

> [!TIP] Point de contrôle
> `codex login status` indique une connexion valide, et `/status` affiche `workspace-write` et `on-request`.

## Étape 2 : écrire AGENTS.md

Lancez `/init`, puis réécrivez le fichier : commandes exactes d'installation, de test et de lint, trois conventions vérifiables, trois interdits. Ajoutez une section `## Code Review Rules` avec vos deux règles les plus importantes.

## Étape 3 : découper par dossier

Si le dépôt a plusieurs applications, déplacez les règles propres à chacune dans un `AGENTS.md` de son dossier. Vérifiez en lançant Codex depuis un sous-dossier et en lui demandant de citer les règles qu'il applique.

## Étape 4 : fixer les réglages

Écrivez un `config.toml` de référence (modèle, effort moyen, `workspace-write`, `on-request`, réseau fermé) et deux profils : `revue` en lecture seule et `chantier` avec effort élevé. Documentez-les dans le README de l'équipe.

## Étape 5 : un premier ticket réel

Choisissez un petit ticket. Rédigez la tâche avec fichier, symptôme, méthode et commande de vérification. Relisez le diff, puis faites relire la PR par un collègue. Notez ce qu'il a fallu corriger et ajoutez une ligne à AGENTS.md si c'est une règle durable.
