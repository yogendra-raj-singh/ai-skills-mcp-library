---
type: mcp
category: Productivity & Office
name: ellmos-ai/n8n-manager-mcp
repo: ellmos-ai/n8n-manager-mcp
official: false
source: https://github.com/ellmos-ai/n8n-manager-mcp
tags: [mcp, productivity-office]
---

# ellmos-ai/n8n-manager-mcp

> [!info] Small context
> Manage n8n workflows: CRUD, synchronization, inspection and execution.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [ellmos-ai/n8n-manager-mcp](https://github.com/ellmos-ai/n8n-manager-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Manage n8n workflows: CRUD, synchronization, inspection and execution.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ellmos-ai - n8n-manager-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
