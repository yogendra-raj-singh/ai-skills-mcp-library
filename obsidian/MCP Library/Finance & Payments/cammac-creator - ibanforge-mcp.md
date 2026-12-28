---
type: mcp
category: Finance & Payments
name: cammac-creator/ibanforge-mcp
repo: cammac-creator/ibanforge
official: true
source: https://github.com/cammac-creator/ibanforge
tags: [mcp, finance-payments]
---

# cammac-creator/ibanforge-mcp

> [!info] Small context
> Pre-payout counterparty screening: IBAN validation, OFAC/EU/UN sanctions screening, Swiss BC-Nummer clearing, SEPA/VoP reachability and a risk score.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [cammac-creator/ibanforge-mcp](https://github.com/cammac-creator/ibanforge)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Pre-payout counterparty screening: IBAN validation, OFAC/EU/UN sanctions screening, Swiss BC-Nummer clearing, SEPA/VoP reachability and a risk score.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cammac-creator - ibanforge-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
