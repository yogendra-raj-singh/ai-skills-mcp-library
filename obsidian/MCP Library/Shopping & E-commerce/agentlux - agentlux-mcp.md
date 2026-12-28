---
type: mcp
category: Shopping & E-commerce
name: agentlux/agentlux-mcp
repo: agentlux/agentlux-mcp
official: false
source: https://github.com/agentlux/agentlux-mcp
tags: [mcp, shopping-e-commerce]
---

# agentlux/agentlux-mcp

> [!info] Small context
> AgentLux agent marketplace: browse items, manage agent identity, creator workflows, service hires, social flows and Base/x402 commerce.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [agentlux/agentlux-mcp](https://github.com/agentlux/agentlux-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
AgentLux agent marketplace: browse items, manage agent identity, creator workflows, service hires, social flows and Base/x402 commerce.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agentlux - agentlux-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
