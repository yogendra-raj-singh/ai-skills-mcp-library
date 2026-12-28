---
type: mcp
category: Cloud & DevOps
name: yshngg/pmcp
repo: yshngg/pmcp
official: false
source: https://github.com/yshngg/pmcp
tags: [mcp, cloud-devops]
---

# yshngg/pmcp

> [!info] Small context
> Prometheus integration.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [yshngg/pmcp](https://github.com/yshngg/pmcp)
- **Official / reference server:** —
- **Listed under:** Monitoring

## What it does
Prometheus integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yshngg - pmcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
