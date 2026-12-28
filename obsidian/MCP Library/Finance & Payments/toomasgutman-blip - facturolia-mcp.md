---
type: mcp
category: Finance & Payments
name: toomasgutman-blip/facturolia-mcp
repo: toomasgutman-blip/facturolia-mcp
official: true
source: https://github.com/toomasgutman-blip/facturolia-mcp
tags: [mcp, finance-payments]
---

# toomasgutman-blip/facturolia-mcp

> [!info] Small context
> Read and validate European e-invoices (Factur-X, ZUGFeRD, XRechnung, UBL, CII) against EN 16931 and flag Factur-X PDF vs embedded XML mismatches.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [toomasgutman-blip/facturolia-mcp](https://github.com/toomasgutman-blip/facturolia-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Read and validate European e-invoices (Factur-X, ZUGFeRD, XRechnung, UBL, CII) against EN 16931 and flag Factur-X PDF vs embedded XML mismatches.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "toomasgutman-blip - facturolia-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
