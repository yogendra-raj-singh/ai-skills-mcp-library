---
type: mcp
category: Cloud & DevOps
name: edgedelta/edgedelta-mcp-server
repo: edgedelta/edgedelta-mcp-server
official: true
source: https://github.com/edgedelta/edgedelta-mcp-server
tags: [mcp, cloud-devops]
---

# edgedelta/edgedelta-mcp-server

> [!info] Small context
> Interact with Edge Delta anomalies, query logs, patterns and events, find root causes and optimize pipelines.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [edgedelta/edgedelta-mcp-server](https://github.com/edgedelta/edgedelta-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Interact with Edge Delta anomalies, query logs, patterns and events, find root causes and optimize pipelines.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "edgedelta - edgedelta-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
