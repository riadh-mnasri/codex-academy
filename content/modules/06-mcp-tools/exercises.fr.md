## Déclarer deux serveurs

Écrivez la configuration pour : un serveur local de documentation lancé par `npx -y docs-mcp`, et un serveur distant de tickets à `https://mcp.exemple.com/mcp`, en lecture seule (outils `search` et `get`), avec un jeton.

<!-- solution -->
```toml
[mcp_servers.docs]
command = "npx"
args = ["-y", "docs-mcp"]

[mcp_servers.tickets]
url = "https://mcp.exemple.com/mcp"
bearer_token_env_var = "TICKETS_TOKEN"
enabled_tools = ["search", "get"]
```
Le jeton est exporté dans votre shell, pas écrit dans le fichier.

## Évaluer un serveur avant de l'installer

Un collègue propose un serveur MCP trouvé sur un forum, qui donne accès en écriture à la base de production. Listez quatre questions à poser avant de l'installer.

<!-- solution -->
1. Qui le maintient, et la version est-elle figée ?
2. A-t-on besoin d'écrire, ou la lecture suffit-elle ?
3. Quels outils exposer exactement (`enabled_tools`) ?
4. Les approbations restent-elles actives pour les écritures, et sur quelle base (préproduction plutôt que production) ?
