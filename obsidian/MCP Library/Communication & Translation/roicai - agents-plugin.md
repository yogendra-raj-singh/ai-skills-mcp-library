---
type: mcp
category: Communication & Translation
name: roicai/agents-plugin
repo: roicai/agents-plugin
official: true
source: https://github.com/roicai/agents-plugin
tags: [mcp, communication-translation]
---

# roicai/agents-plugin

> [!info] Small context
> Company fundamentals from roic.ai: income statements, balance sheets, cash flows, profitability, credit and valuation ratios, plus earnings call transcripts for 68k+ public companies.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [roicai/agents-plugin](https://github.com/roicai/agents-plugin)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Company fundamentals from roic.ai: income statements, balance sheets, cash flows, profitability, credit and valuation ratios, plus earnings call transcripts for 68k+ public companies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "roicai - agents-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
