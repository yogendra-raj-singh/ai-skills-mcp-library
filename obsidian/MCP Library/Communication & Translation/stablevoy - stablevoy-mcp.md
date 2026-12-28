---
type: mcp
category: Communication & Translation
name: stablevoy/stablevoy-mcp
repo: stablevoy/stablevoy-mcp
official: true
source: https://github.com/stablevoy/stablevoy-mcp
tags: [mcp, communication-translation]
---

# stablevoy/stablevoy-mcp

> [!info] Small context
> Create, cancel and look up USDT and USDC invoices, sum up payments and list unmatched transfers across your Stablevoy stores; the docs search works without a key. Store keys cannot move funds or change settings.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [stablevoy/stablevoy-mcp](https://github.com/stablevoy/stablevoy-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Create, cancel and look up USDT and USDC invoices, sum up payments and list unmatched transfers across your Stablevoy stores; the docs search works without a key. Store keys cannot move funds or change settings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "stablevoy - stablevoy-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
