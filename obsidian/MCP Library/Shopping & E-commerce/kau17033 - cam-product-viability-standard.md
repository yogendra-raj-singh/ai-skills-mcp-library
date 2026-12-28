---
type: mcp
category: Shopping & E-commerce
name: kau17033/cam-product-viability-standard
repo: kau17033/cam-product-viability-standard
official: false
source: https://github.com/kau17033/cam-product-viability-standard
tags: [mcp, shopping-e-commerce]
---

# kau17033/cam-product-viability-standard

> [!info] Small context
> For items sold but no profit left — 「売れたのに残らない」 — verdicts counting all six cost items.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [kau17033/cam-product-viability-standard](https://github.com/kau17033/cam-product-viability-standard)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
For items sold but no profit left — 「売れたのに残らない」 — verdicts counting all six cost items.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kau17033 - cam-product-viability-standard": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
