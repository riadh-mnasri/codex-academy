## Un rapport quotidien

Écrivez la commande d'un rapport quotidien qui liste les fichiers modifiés la veille et les risques éventuels, sans rien modifier.

<!-- solution -->
```bash
codex exec -a never -s read-only "Liste les fichiers modifiés depuis hier (git log --since=yesterday --name-only). Pour chacun, une ligne : chemin, risque éventuel. Termine par OK si aucun risque."
```
Lecture seule, aucune approbation possible, format de sortie imposé.

## Un bot interne

Votre équipe veut un bot qui reçoit une demande dans un outil interne et renvoie une proposition de correctif. Quelles briques utilisez-vous et quelles limites posez-vous ?

<!-- solution -->
Le SDK (`@openai/codex-sdk` ou `openai-codex`) pour démarrer un fil par demande et lire `finalResponse`. Limites : un environnement isolé par tâche, `workspace-write` sans réseau, pas de secrets de production, et une PR à relire plutôt qu'un déploiement automatique.
