---
type: mcp
category: Cloud & DevOps
name: strowk/mcp-k8s-go
repo: strowk/mcp-k8s-go
official: false
source: https://github.com/strowk/mcp-k8s-go
tags: [mcp, cloud-devops]
---

# strowk/mcp-k8s-go

> [!info] Small context
> Kubernetes cluster operations.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [strowk/mcp-k8s-go](https://github.com/strowk/mcp-k8s-go)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Kubernetes cluster operations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "strowk - mcp-k8s-go": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
