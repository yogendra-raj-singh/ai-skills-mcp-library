---
type: mcp
category: Cloud & DevOps
name: VictoriaMetrics-Community/mcp-victoriametrics
repo: VictoriaMetrics-Community/mcp-victoriametrics
official: true
source: https://github.com/VictoriaMetrics-Community/mcp-victoriametrics
tags: [mcp, cloud-devops]
---

# VictoriaMetrics-Community/mcp-victoriametrics

> [!info] Small context
> Integration with VictoriaMetrics instance APIs and documentation for monitoring, observability and debugging tasks.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [VictoriaMetrics-Community/mcp-victoriametrics](https://github.com/VictoriaMetrics-Community/mcp-victoriametrics)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Integration with VictoriaMetrics instance APIs and documentation for monitoring, observability and debugging tasks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "victoriametrics-community - mcp-victoriametrics": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
