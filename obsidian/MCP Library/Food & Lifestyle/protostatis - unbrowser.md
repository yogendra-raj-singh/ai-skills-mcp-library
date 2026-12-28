---
type: mcp
category: Food & Lifestyle
name: protostatis/unbrowser
repo: protostatis/unbrowser
official: false
source: https://github.com/protostatis/unbrowser
tags: [mcp, food-lifestyle]
---

# protostatis/unbrowser

> [!info] Small context
> Lightweight native browser that runs JavaScript, follows links, fills forms, manages cookies and returns low-token BlockMaps, without Chrome.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [protostatis/unbrowser](https://github.com/protostatis/unbrowser)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Lightweight native browser that runs JavaScript, follows links, fills forms, manages cookies and returns low-token BlockMaps, without Chrome.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "protostatis - unbrowser": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
