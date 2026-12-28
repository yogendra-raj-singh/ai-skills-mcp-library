---
type: mcp
category: Communication & Translation
name: @frihet/mcp-server
repo: Frihet-io/frihet-mcp
official: false
source: https://github.com/Frihet-io/frihet-mcp
tags: [mcp, communication-translation]
---

# @frihet/mcp-server

> [!info] Small context
> Frihet business management: invoices, expenses, clients, products and quotes.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [@frihet/mcp-server](https://github.com/Frihet-io/frihet-mcp)
- **Official / reference server:** —
- **Listed under:** Finance & Fintech

## What it does
Frihet business management: invoices, expenses, clients, products and quotes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "@frihet - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
