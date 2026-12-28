---
type: mcp
category: Shopping & E-commerce
name: tokenofesteem/mcp
repo: tokenofesteem/mcp
official: true
source: https://github.com/tokenofesteem/mcp
tags: [mcp, shopping-e-commerce]
---

# tokenofesteem/mcp

> [!info] Small context
> Commission a personalized, humorous printed booklet and have it printed and mailed as a gift within the US.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [tokenofesteem/mcp](https://github.com/tokenofesteem/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Commission a personalized, humorous printed booklet and have it printed and mailed as a gift within the US.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tokenofesteem - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
