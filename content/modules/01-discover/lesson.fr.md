---
title: "Découvrir Codex"
summary: "Ce qu'est Codex, où il s'exécute, quels modèles il utilise et avec quelle offre."
icon: Compass
level: beginner
minutes: 15
objectives:
  - "Expliquer ce que fait un agent de code comme Codex"
  - "Situer les surfaces : CLI, extension IDE, application, cloud"
  - "Choisir un modèle et un niveau de raisonnement"
  - "Savoir quelles offres donnent accès à Codex"
takeaways:
  - "Codex est un agent : il lit le dépôt, modifie des fichiers et lance des commandes jusqu'à atteindre l'objectif."
  - "Le même agent existe en CLI, dans l'IDE, dans l'application ChatGPT et dans le cloud."
  - "Le modèle se choisit avec /model ou --model ; l'effort de raisonnement va de low à ultra selon le modèle."
  - "Codex est inclus dans les offres ChatGPT ; avec une clé API, on garde le CLI, le SDK et l'IDE, sans les fonctions cloud."
---

Codex est l'agent de code d'OpenAI. Vous lui confiez une tâche en langage naturel (« corrige le test qui échoue dans `billing/` ») et il travaille dans votre dépôt : il lit les fichiers, propose ou applique des modifications, lance des commandes, puis vous rend la main avec un résumé.

> [!INTUITION] Un développeur junior très rapide, sous surveillance
> Codex sait lire beaucoup de code en peu de temps et exécuter des commandes. Il ne connaît pas vos conventions tant que vous ne les écrivez pas, et il agit dans les limites que vous lui fixez : un bac à sable (sandbox) et une politique d'approbation.

## La boucle d'un agent de code

1. Vous décrivez le résultat attendu et, si possible, comment le vérifier.
2. Codex explore : il lit l'arborescence, ouvre les fichiers utiles, cherche les usages.
3. Il agit : il modifie des fichiers et lance des commandes (tests, lint, build).
4. Il observe le résultat et recommence jusqu'à ce que l'objectif soit atteint.
5. Il résume ce qu'il a fait. Vous relisez le diff.

C'est la différence avec une simple complétion : l'agent enchaîne plusieurs actions et s'appuie sur les retours (un test rouge, une erreur de compilation) pour corriger sa trajectoire.

## Les surfaces

| Surface | Pour quoi faire |
|---|---|
| **CLI** (`codex`) | Travailler dans le terminal, au plus près du dépôt et des outils |
| **Extension IDE** | VS Code, Cursor, Windsurf (extension `openai.chatgpt`), avec des intégrations pour Xcode et JetBrains |
| **Application ChatGPT** | Lancer et suivre des tâches, locales ou dans le cloud |
| **Cloud** | Déléguer une tâche longue à un environnement distant et récupérer le résultat |
| **GitHub** | Demander une revue de PR avec `@codex review` |

Toutes partagent la même logique : une tâche, un contexte, des permissions, un résultat à relire.

## Les modèles

Fin 2026, Codex propose notamment `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-astra` et `gpt-6-luna`. Sans choix explicite, le client utilise le modèle recommandé. Vous changez de modèle avec `/model` dans le CLI ou `--model` (`-m`) au lancement.

L'**effort de raisonnement** règle le temps que le modèle passe à réfléchir avant d'agir : `low`, `medium`, `high`, `xhigh`, `max`, `ultra`, selon ce que le modèle accepte. Plus d'effort donne de meilleurs résultats sur les tâches difficiles, mais coûte plus de temps et d'usage.

> [!TIP] Règle pratique
> Effort moyen pour les tâches courantes, effort élevé pour un bug subtil ou une refonte. Ne montez pas l'effort pour compenser une consigne floue : clarifiez d'abord la demande.

Les anciens modèles sont retirés régulièrement. GPT-5.6 Sol et Terra ont quitté le sélecteur le 2 décembre 2026 ; les conversations qui les utilisent basculent automatiquement à partir du 23 décembre vers GPT-6.2 Sol et GPT-6.1 Terra. Depuis la CLI 0.177.3 (11 décembre 2026), **GPT-6.3 Astra** est le modèle par défaut quand aucun modèle n'est configuré ; il est aussi proposé sur Amazon Bedrock et Google Vertex AI. La 0.178.0 ajoute `/goal` et `/persistent` pour les tâches longues en mode persistant.

## Les offres

Codex est inclus dans les offres ChatGPT (Plus, Pro, Business, Edu, Enterprise, avec des limites d'usage différentes). Vous pouvez aussi vous connecter avec une clé API : le CLI, le SDK et l'extension IDE fonctionnent alors, facturés au tarif de l'API, mais pas les fonctions cloud comme la revue GitHub.

> [!WARNING] Les détails changent vite
> Modèles, limites et offres évoluent tous les mois. Vérifiez la [page des modèles](https://learn.chatgpt.com/codex/models) et le [journal des versions](https://learn.chatgpt.com/codex/changelog) avant une décision d'équipe.
