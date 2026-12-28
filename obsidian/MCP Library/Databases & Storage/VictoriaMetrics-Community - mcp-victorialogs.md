---
type: mcp
category: Databases & Storage
name: VictoriaMetrics-Community/mcp-victorialogs
repo: VictoriaMetrics-Community/mcp-victorialogs
official: true
source: https://github.com/VictoriaMetrics-Community/mcp-victorialogs
tags: [mcp, databases-storage]
---

# VictoriaMetrics-Community/mcp-victorialogs

> [!info] Small context
> Integration with VictoriaLogs APIs and documentation for working with logs and debugging VictoriaLogs instances.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [VictoriaMetrics-Community/mcp-victorialogs](https://github.com/VictoriaMetrics-Community/mcp-victorialogs)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Integration with VictoriaLogs APIs and documentation for working with logs and debugging VictoriaLogs instances.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "victoriametrics-community - mcp-victorialogs": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
