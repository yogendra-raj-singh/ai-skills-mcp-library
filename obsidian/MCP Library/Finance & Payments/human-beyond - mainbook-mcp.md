---
type: mcp
category: Finance & Payments
name: human-beyond/mainbook-mcp
repo: human-beyond/mainbook-mcp
official: true
source: https://github.com/human-beyond/mainbook-mcp
tags: [mcp, finance-payments]
---

# human-beyond/mainbook-mcp

> [!info] Small context
> Convert PDF bank statements into JSON, Excel or CSV with balance validation via the MainBook API. Does not connect to bank accounts.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [human-beyond/mainbook-mcp](https://github.com/human-beyond/mainbook-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Convert PDF bank statements into JSON, Excel or CSV with balance validation via the MainBook API. Does not connect to bank accounts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "human-beyond - mainbook-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
