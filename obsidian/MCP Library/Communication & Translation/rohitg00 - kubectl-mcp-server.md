---
type: mcp
category: Communication & Translation
name: rohitg00/kubectl-mcp-server
repo: rohitg00/kubectl-mcp-server
official: false
source: https://github.com/rohitg00/kubectl-mcp-server
tags: [mcp, communication-translation]
---

# rohitg00/kubectl-mcp-server

> [!info] Small context
> Interact with Kubernetes clusters through natural language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [rohitg00/kubectl-mcp-server](https://github.com/rohitg00/kubectl-mcp-server)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Interact with Kubernetes clusters through natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rohitg00 - kubectl-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
