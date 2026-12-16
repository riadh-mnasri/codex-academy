Mise à jour du 16 décembre 2026. Chaque entrée renvoie au module qui la traite et à la source officielle ([changelog ChatGPT et Codex](https://learn.chatgpt.com/docs/changelog)).

## Semaine du 9 au 16 décembre 2026

- **GPT-6.3 Astra devient le modèle par défaut** (CLI 0.177.3, 11 décembre ; 0.178.0, 15 décembre). Les nouvelles conversations sans modèle configuré l'utilisent ; il est aussi disponible sur Amazon Bedrock et Google Vertex AI. Voir le [module 1](/fr/modules/discover).
- **`/goal` et `/persistent`** (0.178.0) : lancez `/goal` puis envoyez la tâche pour travailler en mode persistant ; `/persistent` active ou coupe ce mode et `Tab` réoriente le tour en cours.
- **`codex exec --cloud`** (0.175.0, 9 décembre) : lancer une tâche cloud depuis un script ou la CI, reprendre un fil cloud et recevoir le résultat en JSON. Les anciennes commandes `codex cloud` et `codex apply` sont **supprimées**. Voir le [module 8](/fr/modules/cloud-review).
- **Application Codex 26.1209** (10 décembre) : « Replier tous les projets » et accès rapide aux revues de code récentes.
- **Quota partagé** (14 décembre) : sur Plus, Pro et Business, l'usage de ChatGPT et de Codex puise dans la même enveloppe.

## Semaine du 1er au 8 décembre 2026

- **Retrait de GPT-5.6 Sol et Terra** (annoncé le 2 décembre) : les fils existants basculent le 23 décembre vers GPT-6.2 Sol et GPT-6.1 Terra.
- **CLI 0.174.0** (4 décembre) : `codex --cloud` et `codex resume --cloud`, vue des tâches cloud, `/status` présenté en onglets.
- **CLI 0.173.0** (2 décembre) : rendu Mermaid et LaTeX dans le terminal, connexions MCP partagées par défaut, option `onFailure` pour bloquer sur l'échec d'un hook. Voir le [module 6](/fr/modules/mcp-tools).
- **Application Codex 26.1204** (8 décembre) sur macOS et Linux, Windows suit via le Microsoft Store.

## Dans l'écosystème

- Le 7 décembre, OpenAI, Microsoft, NVIDIA et Notion ont publié une lettre ouverte « Interoperable Context » : ils s'engagent à construire leurs agents sur des standards communs (MCP, AGENTS.md, Agent Skills). Il s'agit d'un engagement, pas encore d'une spécification.
- La prochaine révision de la spécification MCP est prévue pour le 30 mars 2027.
