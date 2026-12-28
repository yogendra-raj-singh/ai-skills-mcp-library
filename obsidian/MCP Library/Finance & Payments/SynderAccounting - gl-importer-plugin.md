---
type: mcp
category: Finance & Payments
name: SynderAccounting/gl-importer-plugin
repo: SynderAccounting/gl-importer-plugin
official: true
source: https://github.com/SynderAccounting/gl-importer-plugin
tags: [mcp, finance-payments]
---

# SynderAccounting/gl-importer-plugin

> [!info] Small context
> Import CSV/XLSX accounting data into QuickBooks Online or Xero via the Synder Importer API, with field mapping and post-import rules.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [SynderAccounting/gl-importer-plugin](https://github.com/SynderAccounting/gl-importer-plugin)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Import CSV/XLSX accounting data into QuickBooks Online or Xero via the Synder Importer API, with field mapping and post-import rules.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "synderaccounting - gl-importer-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
