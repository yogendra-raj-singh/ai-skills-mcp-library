---
type: mcp
category: Communication & Translation
name: Luminc/peil-mcp
repo: Luminc/peil-mcp
official: true
source: https://github.com/Luminc/peil-mcp
tags: [mcp, communication-translation]
---

# Luminc/peil-mcp

> [!info] Small context
> Peil for Dutch freelancers (ZZP'ers): log hours, draft invoices from unbilled time, and track outstanding and overdue invoices and effective hourly rate.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [Luminc/peil-mcp](https://github.com/Luminc/peil-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Peil for Dutch freelancers (ZZP'ers): log hours, draft invoices from unbilled time, and track outstanding and overdue invoices and effective hourly rate.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "luminc - peil-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
