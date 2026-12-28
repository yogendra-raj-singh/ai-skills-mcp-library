---
type: mcp
category: Productivity & Office
name: w1991e/sess-sdk
repo: w1991e/sess-sdk
official: true
source: https://github.com/w1991e/sess-sdk/tree/master/adapters/mcp
tags: [mcp, productivity-office]
---

# w1991e/sess-sdk

> [!info] Small context
> Let your agent ask a person and continue with their answer.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [w1991e/sess-sdk](https://github.com/w1991e/sess-sdk/tree/master/adapters/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Let your agent ask a person and continue with their answer.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "w1991e - sess-sdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
