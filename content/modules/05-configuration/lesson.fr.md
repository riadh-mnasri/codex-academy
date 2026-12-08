---
title: "Configurer Codex"
summary: "config.toml, profils, configuration de projet et options de ligne de commande : régler Codex une fois pour toutes."
icon: Wrench
level: intermediate
minutes: 20
objectives:
  - "Savoir où vivent les fichiers de configuration"
  - "Régler modèle, effort, sandbox et approbations"
  - "Créer des profils pour différents usages"
  - "Comprendre la configuration de projet et la confiance"
takeaways:
  - "La configuration utilisateur est ~/.codex/config.toml ; CODEX_HOME change ce dossier."
  - "Un .codex/config.toml de projet n'est chargé que si le projet est marqué de confiance."
  - "Les profils regroupent des réglages, choisis avec --profile (-p)."
  - "Une option de ligne de commande (-c clé=valeur) l'emporte pour la session."
---

Taper `-m`, `-s` et `-a` à chaque lancement devient vite pénible. `config.toml` fixe vos défauts.

## Les emplacements

| Fichier | Portée |
|---|---|
| `~/.codex/config.toml` | Vos réglages personnels, tous projets |
| `.codex/config.toml` dans le dépôt | Réglages du projet, **seulement si le projet est de confiance** |

`CODEX_HOME` déplace le dossier `~/.codex`. Certains réglages sensibles (fournisseur de modèle, notifications, profil, télémétrie) ne sont acceptés que dans la configuration utilisateur : un dépôt ne peut pas les imposer.

> [!WARNING] Pourquoi la confiance compte
> Un dépôt cloné depuis internet pourrait contenir un `.codex/config.toml` qui élargit le sandbox. Codex ne le charge que pour les projets que vous avez déclarés de confiance (`projects.<chemin>.trust_level`).

## Un config.toml de départ

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
```

## Les profils

Un profil regroupe des réglages pour un usage : revue en lecture seule, travail long avec effort élevé, etc. Vous le choisissez au lancement avec `--profile` (`-p`). La documentation décrit les profils comme des fichiers de configuration nommés dans `CODEX_HOME` ; un `.codex/config.toml` de projet ignore les clés `profile` et `profiles`.

```bash
codex -p revue "relis la branche courante"
```

## Surcharger pour une session

```bash
codex -c model_reasoning_effort=high "trouve la fuite mémoire"
codex -m gpt-6.2-astra -s read-only "explique ce module"
codex -C ../autre-projet "lance les tests"
```

`-c clé=valeur` modifie n'importe quelle clé pour la session, `-C` (`--cd`) change le dossier de travail. L'ordre de priorité est simple : la ligne de commande l'emporte sur le profil, qui l'emporte sur `config.toml`.

> [!TIP] Vérifier l'effet
> Après chaque changement, `/status` montre la valeur réellement utilisée. C'est le réflexe à avoir quand Codex ne se comporte pas comme prévu.

## Permissions nommées (bêta)

Une configuration plus récente décrit des profils de permissions : `:read-only`, `:workspace`, `:danger-full-access` ou vos propres tables `[permissions.<nom>]`, choisies avec `default_permissions`. Ne les combinez pas avec `sandbox_mode` : c'est l'un ou l'autre.

Référence complète : [config.toml](https://learn.chatgpt.com/codex/config-file/config-reference).
