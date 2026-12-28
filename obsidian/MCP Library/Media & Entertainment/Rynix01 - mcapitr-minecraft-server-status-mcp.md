---
type: mcp
category: Media & Entertainment
name: Rynix01/mcapitr-minecraft-server-status-mcp
repo: Rynix01/mcapitr-minecraft-server-status-mcp
official: true
source: https://github.com/Rynix01/mcapitr-minecraft-server-status-mcp
tags: [mcp, media-entertainment]
---

# Rynix01/mcapitr-minecraft-server-status-mcp

> [!info] Small context
> Official MCP server for [MCAPI.TR](https://mcapi.tr): query Java, Legacy, and Bedrock (RakNet & NetherNet) Minecraft servers, Minecraft 26.4 connection IDs (`id@host`), Java UDP Query plugins, DNS/SRV diagnostics, 24h/7d/30d history, trends, and live banners with no API key.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [Rynix01/mcapitr-minecraft-server-status-mcp](https://github.com/Rynix01/mcapitr-minecraft-server-status-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
Official MCP server for [MCAPI.TR](https://mcapi.tr): query Java, Legacy, and Bedrock (RakNet & NetherNet) Minecraft servers, Minecraft 26.4 connection IDs (`id@host`), Java UDP Query plugins, DNS/SRV diagnostics, 24h/7d/30d history, trends, and live banners with no API key.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rynix01 - mcapitr-minecraft-server-status-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
