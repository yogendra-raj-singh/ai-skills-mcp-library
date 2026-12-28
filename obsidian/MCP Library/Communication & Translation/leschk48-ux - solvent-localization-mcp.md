---
type: mcp
category: Communication & Translation
name: leschk48-ux/solvent-localization-mcp
repo: leschk48-ux/solvent-localization-mcp
official: false
source: https://github.com/leschk48-ux/solvent-localization-mcp
tags: [mcp, communication-translation]
---

# leschk48-ux/solvent-localization-mcp

> [!info] Small context
> EN<->ZH Web3 localization MCP: glossary-enforced translation, 238-term glossary lookup, draft QA. x402 USDC pricing on Solana.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [leschk48-ux/solvent-localization-mcp](https://github.com/leschk48-ux/solvent-localization-mcp)
- **Official / reference server:** —
- **Listed under:** Translation Services

## What it does
EN<->ZH Web3 localization MCP: glossary-enforced translation, 238-term glossary lookup, draft QA. x402 USDC pricing on Solana.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "leschk48-ux - solvent-localization-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
