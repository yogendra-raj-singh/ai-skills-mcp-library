---
type: mcp
category: Food & Lifestyle
name: User0856/snaprender-mcp
repo: User0856/snaprender-integrations
official: false
source: https://github.com/User0856/snaprender-integrations/tree/main/mcp-server
tags: [mcp, food-lifestyle]
---

# User0856/snaprender-mcp

> [!info] Small context
> Capture websites as PNG, JPEG, WebP or PDF with device emulation, dark mode, ad blocking and cookie banner removal.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [User0856/snaprender-mcp](https://github.com/User0856/snaprender-integrations/tree/main/mcp-server)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Capture websites as PNG, JPEG, WebP or PDF with device emulation, dark mode, ad blocking and cookie banner removal.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "user0856 - snaprender-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
