## Declare two servers

Write the configuration for: a local docs server started with `npx -y docs-mcp`, and a remote ticket server at `https://mcp.example.com/mcp`, read only (tools `search` and `get`), with a token.

<!-- solution -->
```toml
[mcp_servers.docs]
command = "npx"
args = ["-y", "docs-mcp"]

[mcp_servers.tickets]
url = "https://mcp.example.com/mcp"
bearer_token_env_var = "TICKETS_TOKEN"
enabled_tools = ["search", "get"]
```
The token is exported in your shell, not written in the file.

## Assess a server before installing it

A colleague suggests an MCP server found on a forum that gives write access to the production database. List four questions to ask before installing it.

<!-- solution -->
1. Who maintains it, and is the version pinned?
2. Do we need to write, or is reading enough?
3. Which tools exactly do we expose (`enabled_tools`)?
4. Do approvals stay on for writes, and on which database (staging rather than production)?
