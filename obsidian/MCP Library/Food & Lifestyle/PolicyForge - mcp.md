---
type: mcp
category: Food & Lifestyle
name: PolicyForge/mcp
repo: PolicyForge/mcp
official: false
source: https://github.com/PolicyForge/mcp
tags: [mcp, food-lifestyle]
---

# PolicyForge/mcp

> [!info] Small context
> Generate, audit and maintain legal policies (privacy, terms, cookies, EULAs, refunds) from a codebase, flagging gaps and drift between code and policy.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [PolicyForge/mcp](https://github.com/PolicyForge/mcp)
- **Official / reference server:** —
- **Listed under:** Legal

## What it does
Generate, audit and maintain legal policies (privacy, terms, cookies, EULAs, refunds) from a codebase, flagging gaps and drift between code and policy.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "policyforge - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
