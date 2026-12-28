---
type: mcp
category: Food & Lifestyle
name: ofershap/real-browser-mcp
repo: ofershap/real-browser-mcp
official: false
source: https://github.com/ofershap/real-browser-mcp
tags: [mcp, food-lifestyle]
---

# ofershap/real-browser-mcp

> [!info] Small context
> Control the user's real Chrome browser via an extension, reusing existing sessions, logins and cookies.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [ofershap/real-browser-mcp](https://github.com/ofershap/real-browser-mcp)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Control the user's real Chrome browser via an extension, reusing existing sessions, logins and cookies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ofershap - real-browser-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
