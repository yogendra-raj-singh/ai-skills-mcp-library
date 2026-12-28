---
type: mcp
category: Cloud & DevOps
name: grafana/mcp-grafana
repo: grafana/mcp-grafana
official: true
source: https://github.com/grafana/mcp-grafana
tags: [mcp, cloud-devops]
---

# grafana/mcp-grafana

> [!info] Small context
> Search dashboards, investigate incidents and query datasources in your Grafana instance.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [grafana/mcp-grafana](https://github.com/grafana/mcp-grafana)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Search dashboards, investigate incidents and query datasources in your Grafana instance.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "grafana - mcp-grafana": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
