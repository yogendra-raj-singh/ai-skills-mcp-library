---
type: mcp
category: Developer Tools & Git
name: Jungle-Grid/mcp-server
repo: Jungle-Grid/mcp-server
official: true
source: https://github.com/Jungle-Grid/mcp-server
tags: [mcp, developer-tools-git]
---

# Jungle-Grid/mcp-server

> [!info] Small context
> Estimate, submit, monitor and fetch logs for GPU inference, training, fine-tuning and batch workloads on Jungle Grid.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [Jungle-Grid/mcp-server](https://github.com/Jungle-Grid/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Estimate, submit, monitor and fetch logs for GPU inference, training, fine-tuning and batch workloads on Jungle Grid.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jungle-grid - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
