---
type: mcp
category: Cloud & DevOps
name: metoro-io/metoro-mcp-server
repo: metoro-io/metoro-mcp-server
official: true
source: https://github.com/metoro-io/metoro-mcp-server
tags: [mcp, cloud-devops]
---

# metoro-io/metoro-mcp-server

> [!info] Small context
> Query and interact with Kubernetes environments monitored by Metoro.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [metoro-io/metoro-mcp-server](https://github.com/metoro-io/metoro-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Query and interact with Kubernetes environments monitored by Metoro.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "metoro-io - metoro-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
