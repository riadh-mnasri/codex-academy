---
title: "Automatiser : codex exec et le SDK"
summary: "Lancer Codex sans interface, dans un script ou une CI, puis l'intégrer dans vos propres outils avec le SDK."
icon: Workflow
level: advanced
minutes: 25
objectives:
  - "Utiliser codex exec en mode non interactif"
  - "Choisir sandbox et approbations pour la CI"
  - "Reprendre une exécution non interactive"
  - "Piloter Codex depuis TypeScript ou Python avec le SDK"
takeaways:
  - "codex exec (alias e) exécute une tâche sans interface et rend la main à la fin."
  - "En CI : -a never, le sandbox le plus étroit et un runner jetable."
  - "codex exec resume reprend une exécution précédente."
  - "Le SDK (@openai/codex-sdk, openai-codex) démarre des fils de conversation et lit la réponse finale depuis votre code."
---

Une fois les bons réglages trouvés en interactif, on veut les rejouer automatiquement : un rapport quotidien, une correction de lint, un résumé de PR.

## codex exec

```bash
codex exec "Résume en cinq puces les changements depuis le dernier tag"
codex e -s read-only -a never "Liste les TODO du dossier src/ avec leur fichier"
```

`codex exec` (alias `e`) lance la tâche, affiche la progression et termine. Les mêmes options que le mode interactif s'appliquent : `-m`, `-s`, `-a`, `-p`, `-c`, `-C`.

> [!TIP] Écrire la tâche comme un contrat
> Le résultat d'un `exec` est lu par un script ou un humain pressé. Demandez un format précis (« une ligne par fichier, format `chemin: problème` ») et une sortie claire en cas d'échec.

## Dans une CI

```yaml
# Exemple de job GitHub Actions (à adapter)
- name: Rapport Codex
  run: codex exec -a never -s read-only "Résume les risques de ce diff : $(git diff origin/main --stat)"
```

Les règles de sécurité de l'automatisation :

1. **Personne pour approuver** : `-a never`.
2. **Le sandbox le plus étroit** : `read-only` pour un rapport, `workspace-write` pour une correction.
3. **Un runner jetable**, sans secrets de production.
4. **Les identifiants dans les secrets de la CI**, jamais dans le dépôt.
5. **Une relecture humaine** avant fusion : l'agent ouvre une PR, il ne pousse pas sur `main`.

## Reprendre et bifurquer

`codex exec` sait reprendre (`resume`) ou bifurquer (`fork`) une exécution. Depuis la version 0.171.0 (20 novembre 2026), `codex exec --remote <ADRESSE>` cible un serveur distant.

## Le SDK

Pour intégrer Codex dans vos outils (un bot interne, une plateforme de tickets), le SDK expose les mêmes capacités depuis le code.

TypeScript (`npm install @openai/codex-sdk`) :

```ts
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run("Ajoute un test pour le panier vide et lance npm test");
console.log(result.finalResponse);
```

Python (`pip install openai-codex`) :

```python
from openai_codex import Codex

codex = Codex()
thread = codex.thread_start()
result = thread.run("Explique l'architecture de ce dépôt")
print(result.final_response)
```

Une version asynchrone (`AsyncCodex`) existe en Python. Pour un client complet (authentification, historique, approbations, événements en flux), la documentation renvoie vers le serveur d'application de Codex.

> [!WARNING] Vérifiez les noms avant de coder
> Les SDK évoluent vite : contrôlez les noms exacts de classes et de méthodes dans la [page du SDK](https://learn.chatgpt.com/codex/codex-sdk) avant de les intégrer.
