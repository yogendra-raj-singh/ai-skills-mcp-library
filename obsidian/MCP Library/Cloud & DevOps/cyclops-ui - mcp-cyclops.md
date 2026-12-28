---
type: mcp
category: Cloud & DevOps
name: cyclops-ui/mcp-cyclops
repo: cyclops-ui/mcp-cyclops
official: true
source: https://github.com/cyclops-ui/mcp-cyclops
tags: [mcp, cloud-devops]
---

# cyclops-ui/mcp-cyclops

> [!info] Small context
> Manage Kubernetes resources through the Cyclops abstraction.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [cyclops-ui/mcp-cyclops](https://github.com/cyclops-ui/mcp-cyclops)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Manage Kubernetes resources through the Cyclops abstraction.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cyclops-ui - mcp-cyclops": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
