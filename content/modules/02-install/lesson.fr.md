---
title: "Installer et démarrer"
summary: "Installer le CLI, se connecter, lancer une première tâche et connaître les commandes de base."
icon: Terminal
level: beginner
minutes: 15
objectives:
  - "Installer le CLI Codex et le mettre à jour"
  - "Se connecter avec ChatGPT ou une clé API"
  - "Mener une première tâche de bout en bout"
  - "Utiliser /init, /status, /model et /review"
takeaways:
  - "npm install -g @openai/codex ou le script d'installation officiel installent le CLI."
  - "Au premier lancement de codex, choisissez « Sign in with ChatGPT » ; codex login status vérifie la connexion."
  - "/init crée un AGENTS.md de départ, /status affiche la configuration de la session."
  - "Relisez toujours le diff avant de committer."
---

## Installer le CLI

Deux méthodes officielles :

```bash
# Avec npm (Node.js requis)
npm install -g @openai/codex

# macOS et Linux : le script d'installation publié par OpenAI
# (même commande pour mettre à jour, voir la page CLI de la documentation)
```

Le script se trouve sur la [page CLI](https://learn.chatgpt.com/codex/cli). Comme pour tout script téléchargé, lisez-le avant de l'exécuter. Avec npm, vous pouvez figer une version, par exemple `npm install -g @openai/codex@0.178.0` (version du 15 décembre 2026).

## Se connecter

Placez-vous dans un projet et lancez `codex`. Au premier démarrage, choisissez **Sign in with ChatGPT** (ou une autre méthode proposée, comme une clé API). Ensuite :

```bash
codex login status   # qui est connecté, et comment
codex logout         # supprime les identifiants enregistrés
```

> [!WARNING] Une clé API est un secret
> Ne la collez jamais dans un fichier du dépôt. Utilisez la connexion ChatGPT ou une variable d'environnement définie hors du projet.

## Une première tâche

```bash
cd mon-projet
codex "Explique l'architecture de ce dépôt en dix lignes, puis liste les commandes de test"
```

Codex lit le dépôt et répond. Enchaînez avec une vraie modification, petite et vérifiable :

```text
Ajoute un test pour le cas où le panier est vide dans cart.test.ts,
puis lance npm test -- cart. Ne modifie pas le code de production.
```

Vous pouvez joindre une image (une capture d'erreur, une maquette) avec `--image` (`-i`), et autoriser la recherche web avec `--search`.

## Les commandes slash utiles

| Commande | Rôle |
|---|---|
| `/init` | Crée un `AGENTS.md` de départ à partir du dépôt |
| `/status` | Affiche la configuration de la session (modèle, permissions, dossier) |
| `/permissions` | Choisit ce que Codex peut faire sans demander |
| `/model` | Change le modèle et l'effort de raisonnement |
| `/review` | Fait relire vos changements par Codex |

## Reprendre une session

```bash
codex resume --last      # reprend la dernière session
codex resume <id>        # reprend une session précise
codex fork               # repart d'une session existante sur une nouvelle branche de conversation
```

> [!TIP] La boucle qui marche
> Petite tâche, critère de vérification, relecture du diff, commit. Puis la suivante. Une session par sujet évite de mélanger les contextes.
