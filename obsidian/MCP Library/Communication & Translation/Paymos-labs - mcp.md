---
type: mcp
category: Communication & Translation
name: Paymos-labs/mcp
repo: Paymos-labs/mcp
official: true
source: https://github.com/Paymos-labs/mcp
tags: [mcp, communication-translation]
---

# Paymos-labs/mcp

> [!info] Small context
> Official Paymos Merchant MCP server for stablecoin (USDT, USDC, USD1, DAI) and gold-backed XAUT payments across 13 deposit / 11 withdrawal networks: 188 remote OAuth 2.1 workspace tools (`https://app.paymos.io/connect/merchant-mcp`) and 191 tools via local CLI bridge (`npx -y @paymos/mcp`) for invoices, payment channels, refunds, withdrawals, balances, and webhook verification.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [Paymos-labs/mcp](https://github.com/Paymos-labs/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Official Paymos Merchant MCP server for stablecoin (USDT, USDC, USD1, DAI) and gold-backed XAUT payments across 13 deposit / 11 withdrawal networks: 188 remote OAuth 2.1 workspace tools (`https://app.paymos.io/connect/merchant-mcp`) and 191 tools via local CLI bridge (`npx -y @paymos/mcp`) for invoices, payment channels, refunds, withdrawals, balances, and webhook verification.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "paymos-labs - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
