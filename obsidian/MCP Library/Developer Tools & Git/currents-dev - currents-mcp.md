---
type: mcp
category: Developer Tools & Git
name: currents-dev/currents-mcp
repo: currents-dev/currents-mcp
official: true
source: https://github.com/currents-dev/currents-mcp
tags: [mcp, developer-tools-git]
---

# currents-dev/currents-mcp

> [!info] Small context
> Fix Playwright test failures reported to Currents.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [currents-dev/currents-mcp](https://github.com/currents-dev/currents-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Fix Playwright test failures reported to Currents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "currents-dev - currents-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
