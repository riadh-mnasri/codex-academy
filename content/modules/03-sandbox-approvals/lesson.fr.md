---
title: "Sandbox et approbations"
summary: "Les deux réglages qui décident de ce que Codex peut faire seul : le bac à sable et la politique d'approbation."
icon: ShieldCheck
level: intermediate
minutes: 20
objectives:
  - "Distinguer sandbox (ce qui est possible) et approbation (ce qui est demandé)"
  - "Choisir entre read-only, workspace-write et danger-full-access"
  - "Choisir entre on-request et never"
  - "Savoir quand --yolo est acceptable"
takeaways:
  - "Le sandbox limite techniquement ce que les commandes peuvent toucher ; la politique d'approbation décide quand Codex vous demande."
  - "workspace-write + on-request est le bon défaut pour travailler au quotidien."
  - "Le réseau est coupé par défaut en workspace-write ; network_access l'ouvre explicitement."
  - "--yolo supprime sandbox et approbations : seulement dans un environnement isolé et jetable."
---

Un agent qui exécute des commandes peut faire du bien (lancer les tests) comme du mal (supprimer un dossier, envoyer des données sur le réseau). Codex sépare deux questions.

> [!INTUITION] Les murs et le videur
> Le **sandbox**, ce sont les murs : ce que les commandes peuvent physiquement atteindre (fichiers, réseau). La **politique d'approbation**, c'est le videur : quand Codex doit vous demander avant d'agir. On règle les deux.

## Les modes de sandbox

| Mode | Fichiers | Usage |
|---|---|---|
| `read-only` | Lecture seule | Explorer, expliquer, faire un audit |
| `workspace-write` | Écriture dans le dossier de travail (et les dossiers ajoutés) | Le quotidien : modifier et tester |
| `danger-full-access` | Tout le système | Rarement, dans une machine dédiée |

En ligne de commande : `--sandbox` (`-s`), par exemple `codex -s read-only "audite ce module"`. Dans `config.toml` : `sandbox_mode = "workspace-write"`.

En `workspace-write`, vous ajustez les détails :

```toml
[sandbox_workspace_write]
network_access = false          # le réseau reste coupé par défaut
writable_roots = ["/tmp/build"] # dossiers inscriptibles en plus
```

Pour un autre dossier ponctuel : `--add-dir ../lib-commune`.

## La politique d'approbation

| Valeur | Comportement |
|---|---|
| `on-request` | Codex travaille dans les limites du sandbox et vous demande quand il veut en sortir |
| `never` | Codex ne demande jamais : ce qui dépasse le sandbox échoue |

En ligne de commande : `--ask-for-approval` (`-a`). Une forme `granular` permet de régler finement certains types de demandes dans `config.toml`. Les anciennes valeurs `untrusted` et `on-failure` ne sont plus à utiliser : la première n'est plus supportée, la seconde est dépréciée.

> [!TIP] Le bon défaut
> `workspace-write` + `on-request` : Codex modifie et teste librement dans le projet, et vous demande pour tout le reste (réseau, fichiers extérieurs). `/permissions` change ce réglage en cours de session.

## Les raccourcis risqués

- `--approve-for-me` (alias `--not-so-yolo`) : approbations à la demande plus `workspace-write`.
- `--yolo` (`--dangerously-bypass-approvals-and-sandbox`) : **aucun** sandbox, **aucune** approbation. La documentation le réserve aux environnements durcis.

> [!WARNING] Quand utiliser --yolo
> Dans un conteneur jetable, sans secrets, sans accès à la production, avec un dépôt que vous pouvez recloner. Jamais sur votre poste avec vos clés SSH et vos identifiants cloud.

## En automatisation

Dans une CI, il n'y a personne pour approuver. On combine `-a never` avec le sandbox le plus étroit qui permette la tâche, par exemple `codex exec -a never -s read-only "résume les changements"` pour un rapport, ou `workspace-write` si Codex doit corriger des fichiers dans un runner isolé.

## Lire ce qui est réellement actif

`/status` affiche le mode de sandbox et la politique en vigueur. Vérifiez-le quand un comportement vous surprend : un profil ou un `config.toml` de projet a peut-être changé la valeur.
