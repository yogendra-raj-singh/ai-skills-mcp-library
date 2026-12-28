---
type: mcp
category: Shopping & E-commerce
name: Apirro-AI/apirro-mcp
repo: Apirro-AI/apirro-mcp
official: true
source: https://github.com/Apirro-AI/apirro-mcp
tags: [mcp, shopping-e-commerce]
---

# Apirro-AI/apirro-mcp

> [!info] Small context
> Agentic commerce infrastructure: scan any website's readiness for AI shopping agents and explore MCP, UCP and AP2 protocols. Read-only, no auth.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [Apirro-AI/apirro-mcp](https://github.com/Apirro-AI/apirro-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Agentic commerce infrastructure: scan any website's readiness for AI shopping agents and explore MCP, UCP and AP2 protocols. Read-only, no auth.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "apirro-ai - apirro-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
