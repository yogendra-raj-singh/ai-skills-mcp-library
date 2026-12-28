---
type: mcp
category: Local System & Desktop
name: luisgf/infrabroker
repo: luisgf/infrabroker
official: false
source: https://github.com/luisgf/infrabroker
tags: [mcp, local-system-desktop]
---

# luisgf/infrabroker

> [!info] Small context
> Self-hosted SSH and Kubernetes access broker: ephemeral per-operation credentials the model never sees, per-command firewall, human approvals and audit log.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [luisgf/infrabroker](https://github.com/luisgf/infrabroker)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Self-hosted SSH and Kubernetes access broker: ephemeral per-operation credentials the model never sees, per-command firewall, human approvals and audit log.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "luisgf - infrabroker": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
