---
type: mcp
category: Food & Lifestyle
name: CydVilla/peckish
repo: CydVilla/peckish
official: false
source: https://github.com/CydVilla/peckish
tags: [mcp, food-lifestyle]
---

# CydVilla/peckish

> [!info] Small context
> Order food and groceries on DoorDash via its CLI (macOS arm64): search stores, compare fee-included totals, build carts; orders need user approval.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [CydVilla/peckish](https://github.com/CydVilla/peckish)
- **Official / reference server:** —
- **Listed under:** Delivery

## What it does
Order food and groceries on DoorDash via its CLI (macOS arm64): search stores, compare fee-included totals, build carts; orders need user approval.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cydvilla - peckish": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
