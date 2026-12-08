## Régler pour chaque situation

Donnez le sandbox et la politique d'approbation pour :

1. Un audit de sécurité d'un dépôt client que vous ne voulez pas modifier.
2. Votre travail quotidien sur votre projet.
3. Un job de CI qui corrige le lint et ouvre une PR, dans un runner jetable.
4. Une migration qui doit installer des paquets depuis internet.

<!-- solution -->
1. `read-only` + `on-request` (ou `never` si vous ne voulez aucune demande).
2. `workspace-write` + `on-request`.
3. `workspace-write` + `never` : personne pour approuver, écriture limitée au dépôt cloné.
4. `workspace-write` + `on-request` avec `network_access = true` le temps de la migration, ou une approbation au cas par cas.

## Repérer le danger

Un collègue partage cette commande dans le wiki : `codex --yolo "nettoie les vieux fichiers du serveur"`, à lancer sur la machine de préproduction. Que lui répondez-vous ?

<!-- solution -->
`--yolo` retire le sandbox et les approbations : Codex pourra supprimer n'importe quoi, sans vous demander. Sur une machine partagée qui contient des secrets, c'est à proscrire. Proposez `workspace-write` + `on-request` dans le dossier concerné, une liste précise des fichiers à supprimer, et une relecture avant exécution.
